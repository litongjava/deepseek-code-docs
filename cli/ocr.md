# 本地 OCR

DeepSeek Code 内置可选的本地 PP-OCRv6 引擎（独立 `dc-ocr-worker` 子进程 + ONNX Runtime），支持硬件自适应预算、按需懒启动与空闲自动回收。CLI（`dcl`）与 Desktop（`dcd`）共用同一套核心引擎。

## OCR 何时会介入

本地 OCR 只在以下三类场景介入，不会影响纯文本对话与多模态模型的原生视觉体验：

### 1. 图片消息（请求发往模型前的自动策略）

在构建发往上游模型的请求副本时（覆盖 OpenAI Chat Completions / Responses、Anthropic Messages 与 Gemini 协议），引擎按模型的 `imageMode`（配置文件字段 `image_mode`）与已知视觉能力决定是否调用本地 OCR：

| 模型配置 / 类型 | 是否触发本地 OCR | 实际发给模型的内容 |
|---|---|---|
| 显式设为 `imageMode: "ocr_text"` | **介入** | 本地 OCR 识别出的文字块（含来源路径提示） |
| 显式设为 `imageMode: "preserve"` | **不介入** | 原始图片字节直传 |
| 未显式设置，且属于已知纯文本模型（如 `deepseek-v4-pro`、`deepseek-chat`、`qwen3-coder` 等） | **介入** | 本地 OCR 识别出的文字块 |
| 未显式设置，且属于多模态模型，或未知 / 自定义模型（即便旧配置曾写入 `supports_vision: false`） | **不介入** | 原始图片字节直传 |

- **不改写会话历史**：OCR 只替换当次发往上游的请求副本，会话数据库里仍保存原始图片字节；切回多模态模型后无需重新贴图即可直接看原图。
- **按内容去重与进度反馈**：同一张图片按 SHA-256 缓存，多轮对话不重复识别；识别期间 CLI 状态行与 Desktop 底部实时显示阶段进度与加速后端（CPU / DirectML / CUDA / OpenVINO / QNN），结束或取消后自动清除。
- **缺包降级**：在需要 OCR 的模式下若本机未安装 OCR 运行包，会生成明确的失败提示文本，而不会把纯文本模型无法处理的原图发给上游。

### 2. 扫描与混合 PDF（`Read` 工具按页介入）

PDF 是否触发 OCR 以**单页**为单位判断，而不是整份文档一刀切：

- **文字层页（不介入 OCR）**：单页可直接提取至少 20 个非空白字符，或属于无图像的极简封面/分隔页——直接返回文字层，**零 OCR 耗时**，也不启动 OCR worker。
- **扫描页 / 图像页（按需介入 OCR）**：单页无足够文字且包含图像 XObject（含嵌套 Form XObject），或文字层为空/解析失败——调用 `Read(file_path, pages="...")` 时由本地 `pdfium` 渲染后送入本地 OCR，默认开启版面分析（`PP-DocLayoutV4`），检出印章、表格或数学公式区域时自动联动已安装的对应专项模型。结果按页写入 `<data>/cache/ocr/<pdf_sha256>/` 的 `v4` 磁盘缓存，同时落盘已转正的页面渲染图（`pNNNN_dpiNNN.png`），输出页眉标注 `--- Page N (OCR from <image_path>) ---`（后续读取同页直接命中缓存）。
  - 对于视觉模型（`imageMode: "preserve"`），可直接调用 `Read` 读取页眉给出的 `cache/ocr/` 渲染图，用原生视觉复核印章、表格、手写或关键数字。
  - 单次 `Read` 受每批未缓存扫描页上限约束，超出部分标注 `(OCR deferred)` 并返回 `deferred_ocr_pages`，供模型继续分批读取。
  - 若本机未放置已校验的 `pdfium`（Windows x64 钉扎非 V8 `chromium/8179` 的 `pdfium.dll` 与同目录证明归档 `pdfium-win-x64.tgz`），仅扫描页返回明确安装提示，**不销毁也不重启 worker**，文字层页与普通截图 OCR 均不受影响。
- **本机路径直读 vs 附件上传**：
  - 在 CLI 或本机场景下，直接把本地 PDF 路径交给模型调用 `Read(file_path, pages)` 即可，无需额外上传或复制文件。
  - 在 **Desktop 客户端**通过回形针或「添加附件」选择本地文件时，直接调用 Tauri 原生文件选择框（`dialog.open`）获取原始绝对路径，经 `/api/uploads/local-ref` **零拷贝**登记该文件的进程级只读 `Read` 白名单并生成 Document Manifest（不复制到 `<data>/uploads/`）。
  - 在 **Web / 浏览器模式**（或通过浏览器文件选择框拖入文件时），`/api/upload` 支持最大 **100 MiB** 的 PDF 落盘到 `<data>/uploads/` 并按路径引用（不再受 5 MiB Base64 内联限制）。落盘或登记瞬间只执行**零 OCR 开销**的 Document Manifest 预扫描（统计总页数、文字层页段、扫描页段、旋转页、A3/宽幅页与第 1–2 页文字预览），**只有模型实际调用 `Read` 读取扫描页时，OCR 才会介入**。

### 3. 模型主动调用 `OcrImage` 工具

无论当前使用的是纯文本模型还是多模态视觉模型，模型都可以按需通过 `ToolLoad` 加载并显式调用 `OcrImage` 工具，对本地图片文件或已保存的截图执行局部裁切（`region`）、缩放（`scale`）、旋转（`rotate` / `auto_rotate`）以及可选版面/印章/表格/公式分析（`use_layout` / `use_seal` / `use_table` / `use_formula`）。

- **加载时自动注入本地 OCR 环境提示**：当模型通过 `ToolLoad` 加载 `OcrImage` 时，引擎会在下一轮请求中自动注入一条按操作系统区分的 `user` role `<system-reminder>`，告知本机 `dc-ocr-worker`（Windows 为 `dc-ocr-worker.exe`）与运行库是否存在及其路径、已安装的本地 `.onnx` 模型清单、`OcrImage` 底层实际调用 `dc-ocr-worker` 的机制，以及内置 `paddle-ocr-docs` skill 的调用入口。
- **内置 `paddle-ocr-docs` Skill**：默认随产品内置，包含 `dc-ocr-worker` 命令行与帧协议详情、各模型用途，以及 Python 直接调用 `dc-ocr-worker` 或使用 `onnxruntime` 加载本地 `.onnx` 模型的参考模板。

## 什么时候完全不会介入

- 纯文字对话、代码读写、普通文本 / `.ipynb` 文件的 `Read`；
- 多模态模型或未知模型（未手动设为 `ocr_text`）收发普通截图；
- 纯文字层 PDF 的 `Read`；
- PDF 上传瞬间的 Document Manifest 预扫描阶段。

## 运行依赖与打包

- **基础图片 OCR**：需要同目录或打包好的 `dc-ocr-worker`（Windows 为 `dc-ocr-worker.exe`）、PP-OCRv6 模型（`PP-OCRv6_det_small.onnx`、`PP-OCRv6_rec_small.onnx`）与 `onnxruntime` 动态库（`onnxruntime.dll` / `libonnxruntime.so` / `libonnxruntime.dylib`）。
- **增强模型（全部可选，缺失时静默跳过）**：整页方向 `PP-LCNet_x1_0_doc_ori.onnx`、单行方向 `PP-LCNet_x0_25_textline_ori.onnx`、曲面展平 `UVDoc.onnx`、版面分析 `PP-DocLayoutV4.onnx`、印章检测 `PP-OCRv4_server_seal_det.onnx` / `PP-OCRv4_mobile_seal_det.onnx`、表格结构 `SLANet_plus.onnx`（+ `table_structure_dict_ch.txt`）、数学公式 `PP-FormulaNet_plus-S.onnx`（+ `unimernet_tokenizer.json`）。
- **扫描 PDF 渲染（可选）**：Windows x64 需在 `ocr-package/runtime/` 同目录放置 `bblanchon/pdfium-binaries` `chromium/8179` 非 V8 版本的 `pdfium.dll` 及其证明归档 `pdfium-win-x64.tgz`（worker 加载前离线校验归档 SHA-256 与成员哈希，未校验版本 fail-closed）。
- **组装本地包**：`node scripts/prepare-ocr-package.mjs --from <目录>` 会在复制前校验所有必需文件与可选 PDFium 归档/DLL 对的哈希。
