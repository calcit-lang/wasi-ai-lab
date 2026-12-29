# wasi-ai-lab

> 状态：`experimental`（实验性 Calcit WASI × AI 工程实验室）

在一个零外部依赖的单文件 `calcit.cirru` 中，通过 3 个命名 `:entries` 展示 Calcit WASI 在 AI Agent 工具沙箱、确定性 Eval 流水线与 SSE 流式代理中的完整落地路径，并附带面向宿主侧 GPU 推理的 WIT 契约原型与工程对比文档。

在线浏览源码：<a href="https://repo.calcit-lang.org/calcit-viewer/?repo=calcit-lang/wasi-ai-lab" target="_blank" rel="noopener noreferrer">Calcit Viewer</a>

## 三个命名入口（Single `calcit.cirru`）

| Entry | 命名空间 | 构建目标 | 用途 |
| --- | --- | --- | --- |
| `:tool-sandbox` | `wasi-ai.sandbox` | WASI Preview 1（`--boundary native` / `calcit-wasi-exec`） | 基于 `FsPath` 的沙箱化 AI Agent 文件工具集（`list-dir`、`read-file`、`word-stats`、`search-text`），输出闭合 JSON 结果 |
| `:eval-runner` | `wasi-ai.eval` | WASI Preview 1（`--boundary native` / `calcit-wasi-exec`） | 读取 JSON 数据集并按名义 `EvalCase` 校验，执行确定性断言（`exact` / `contains` / `json-contains` + `max_chars` 预算），输出 Markdown 与 JSON 汇总 |
| `:sse-proxy` | `wasi-ai.sse` | WASI HTTP Component（`--world http`） | 基于 `http-stream-response!` + `http-stream-write!` 的流式 SSE AI 代理（`/health`、`/api/tools`、`/api/chat/stream`） |

## 快速体验

### 1. 沙箱化 AI Agent 工具（`:tool-sandbox`）

使用 `calcit-wasi-exec`（内置 Wasmtime AOT `.cwasm` 缓存，热启动毫秒级）在受控目录权限下运行工具：

```bash
calcit-wasi-exec --entry tool-sandbox -- list-dir .
calcit-wasi-exec --entry tool-sandbox -- word-stats README.md
calcit-wasi-exec --entry tool-sandbox -- search-text README.md WASI
calcit-wasi-exec --entry tool-sandbox -- read-file samples/eval-dataset.json
```

### 2. 确定性 LLM Eval 运行器（`:eval-runner`）

仓库内置了样例数据集 [`samples/eval-dataset.json`](samples/eval-dataset.json)：

```bash
calcit-wasi-exec --entry eval-runner -- samples/eval-dataset.json
```

### 3. 流式 SSE HTTP 代理（`:sse-proxy`）

编译为标准 `wasi:http/incoming-handler` WebAssembly Component 并用 `wasmtime serve` 启动：

```bash
mkdir -p build
calcit wasi --entry sse-proxy --world http --output build/sse-proxy.wasm calcit.cirru
wasmtime serve --addr 127.0.0.1:8080 build/sse-proxy.wasm
```

请求示例：

```bash
curl -s http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/api/tools
curl -N -X POST http://127.0.0.1:8080/api/chat/stream \
  -H 'content-type: application/json' \
  -d '{"prompt":"Explain Calcit WASI"}'
```

## WASI × GPU 联动原型与文档

- [`wit/gpu-inference.wit`](wit/gpu-inference.wit)：`package calcit:gpu@0.1.0` / `interface inference` 闭合 WIT 契约，覆盖设备枚举（`list-devices`）、有界文本生成（`generate`）、批量向量化（`embed`）与张量前向执行（`run-tensor`）。
- [`docs/wasi-gpu-bridge.md`](docs/wasi-gpu-bridge.md)：对比当前三条可落地的 WASI × GPU 路径（`wasi-nn` `-S nn`、WIT Component Host Bridge `defwasm-import`、本地 Ollama/vLLM + `calcit:http/upstream`）。

## 校验与测试

```bash
calcit calcit.cirru edit format
calcit calcit.cirru --entry tool-sandbox --check-only --all-defs --include-tests
calcit calcit.cirru --entry eval-runner --check-only --all-defs --include-tests
calcit calcit.cirru --entry sse-proxy --check-only --all-defs --include-tests
calcit calcit.cirru fix --workflow strict --verify --format json
calcit calcit.cirru analyze weak-types --summary-only --format json
calcit calcit.cirru test --entry tool-sandbox --require-match --summary-only
calcit calcit.cirru test --entry eval-runner --require-match --summary-only
calcit calcit.cirru test --entry sse-proxy --require-match --summary-only
```

## 契约与维护

- **状态**：`experimental`（用于验证 Calcit WASI 与 AI 工具链结合形态，不承诺长期 API 稳定）。
- **版本与依赖**：纯核心零外部依赖（`deps.cirru` 声明 `:calcit-version |>=0.80.6`，`:version |0.1.0`）。
- **源码编辑规范**：`calcit.cirru` 仅通过 `calcit query` / `calcit edit` / `calcit tree` 结构化修改，仓库已配置 `.claude/hooks/block-calcit-snapshot-edit.sh` 阻止直接文本改写。

## 限制

- `:sse-proxy` 的 `/api/chat/stream` 默认输出确定性演示分块流，对接真实本地模型推理服务时需按 `docs/wasi-gpu-bridge.md` 配置 `calcit:http/upstream@0.1.0` 与 `CALCIT_HTTP_UPSTREAM`。
- `wit/gpu-inference.wit` 仅定义宿主与组件间的 WIT 接口契约，不含绑定 CUDA/Metal/wgpu 驱动的宿主二进制实现。
- `:tool-sandbox` 与 `:eval-runner` 仅能访问 WASI 宿主显式通过 `--dir` 授予的目录树。
