# WASI × GPU 联动工程指南

WebAssembly / WASI 沙箱本身不直接暴露裸 GPU 驱动或 CUDA/Metal 指针；AI 工作负载要在保持 WASI 隔离与轻量启动的同时使用 GPU 算力，核心做法是由宿主侧通过受控接口桥接加速设备。本文对比当前可落地的三条 WASI × GPU 路径，并说明如何与本仓库的 [`wit/gpu-inference.wit`](../wit/gpu-inference.wit) 及 Calcit `defwasm-import` 配合使用。

## 三条可落地路径对比

| 路径 | 典型栈 | 延迟特征 | 沙箱边界 | 适用场景 |
| --- | --- | --- | --- | --- |
| **1. Wasmtime `wasi-nn` (`-S nn`)** | Wasmtime + ONNX Runtime / OpenVINO / PyTorch / llama.cpp | 进程内直连，无网络序列化开销 | 按图模型目录与执行目标授权 | 单机 CLI、离线 embedding、固定图模型推理 |
| **2. WIT Component Host Bridge (`defwasm-import`)** | Calcit Component + 自定义 Rust Wasmtime 宿主（`wgpu` / Candle / CUDA / Metal） | 进程内 Canonical ABI 拷贝，低微秒级调用 | 显式 WIT 接口与名义错误契约，默认拒绝未声明能力 | 需要自定义 KV cache、量化模型、多卡调度或统一业务推理契约的服务 |
| **3. 本地 GPU 推理服务 + `calcit:http/upstream`** | Calcit `--world http` + Ollama / vLLM / `llama-server` | 本地回环 HTTP/SSE 延迟（通常 0.5–3 ms 额外开销） | `CALCIT_HTTP_UPSTREAM` 白名单与请求/响应字节上限 | 已有模型服务、多租户共享显存、快速接入 OpenAI 兼容推理接口 |

## 路径 1：Wasmtime `wasi-nn`（`-S nn`）

`wasi-nn` 是 WASI 标准化的神经网络推理接口，Wasmtime 通过 `-S nn` 与 `--dir` / `--wasi nn-graph=...` 将模型权重预加载在宿主内存中，guest 仅通过图句柄与张量缓冲区提交推理：

- 适合固定 ONNX/GGUF 图执行，无需为每种模型重写宿主绑定。
- 在 Calcit 中可通过 `defwasm-import` 对接 `wasi:nn/graph`、`wasi:nn/tensor` 与 `wasi:nn/inference`，或通过轻量 Rust 宿主把 `wasi-nn` 封装成更高层的业务接口。

## 路径 2：WIT Component Host Bridge（`wit/gpu-inference.wit` + `defwasm-import`）

当业务需要直接表达文本生成、批量 embedding 或带 `dtype` 的张量推理时，[`wit/gpu-inference.wit`](../wit/gpu-inference.wit) 给出了面向 `calcit:gpu/inference@0.1.0` 的最小闭合 WIT 契约，涵盖：

- `list-devices`：查询宿主可见的 `cpu` / `metal` / `cuda` / `vulkan` / `webgpu` 设备与显存容量。
- `generate`：传入 prompt 与 `generation-config`，返回 `generation-response`（含 token 统计与耗时）或闭合 `gpu-error`。
- `embed`：批量计算归一化向量 embedding。
- `run-tensor`：按 `shape`、`tensor-dtype` 和字节缓冲执行单次张量前向计算。

在 Calcit 侧，可直接声明对应的名义类型与同步 `defwasm-import`（字段顺序与 WIT `record` / `variant` 一致）：

```cirru
defenum DeviceKind (:cpu) (:metal) (:cuda) (:vulkan) (:webgpu)

defstruct DeviceInfo (:name String) (:kind DeviceKind) (:memory-mb UInt32)

defstruct GenerationConfig (:model String) (:max-tokens UInt32) (:temperature Float32) (:top-p Float32)

defstruct GenerationResponse (:text String) (:prompt-tokens UInt32) (:completion-tokens UInt32) (:latency-ms UInt32)

defenum GpuError
  :device-unavailable String
  :model-not-found String
  :invalid-tensor String
  :out-of-memory String
  :timeout UInt32
  :backend String

defwasm-import gpu-list-devices () |calcit:gpu/inference@0.1.0 |list-devices
defwasm-import gpu-generate (prompt config) |calcit:gpu/inference@0.1.0 |generate
```

构建时使用 `calcit wasi --world component --output build/gpu-worker.wasm calcit.cirru`（或在 `--world http` 服务中直接导入），宿主侧用 `wasmtime::component::bindgen!` 生成 Rust trait 并接入 `wgpu`、Metal、CUDA 或 Candle 实现即可。

## 路径 3：本地 GPU 推理服务（Ollama / vLLM）+ `calcit:http/upstream`

对于已经运行的本地或内网 GPU 推理守护进程（例如 Ollama `http://127.0.0.1:11434` 或 vLLM `http://127.0.0.1:8000`），WASI HTTP 组件无需绑定本地驱动，直接通过 Calcit 内置的有界出站接口 `calcit:http/upstream@0.1.0` 调用推理服务，再用本仓库 `:sse-proxy` 中的 `http-stream-response!` / `http-stream-write!` 向客户端输出 SSE 增量流：

```bash
wasmtime serve -Scli=y \
  --env CALCIT_HTTP_UPSTREAM=http://127.0.0.1:11434 \
  --addr 127.0.0.1:8080 build/sse-proxy.wasm
```

该方式共享同一份显存驻留模型，支持多组件实例并发复用，且天然符合 fail-closed 白名单与 4 MiB 载荷边界。

## 限制

- 本仓库的 `wit/gpu-inference.wit` 是接口契约与桥接原型，不包含预编译的 CUDA/Metal/wgpu Rust 宿主二进制。
- WASI 沙箱内不支持直接零拷贝共享宿主机 GPU 显存指针，张量与文本载荷需经 Canonical ABI 线性内存边界传递。
- `calcit:http/upstream@0.1.0` 当前为有界缓冲出站调用，适合非超长响应聚合，不直接透传无限长度的上游原始 TCP 流。
