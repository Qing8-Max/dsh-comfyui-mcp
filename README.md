# dsh-comfyui-mcp

把本机 ComfyUI 接成 DeepSeek Harness（DSH）的 MCP 服务：既能读、改、跑 ComfyUI 工作流库里已有的工作流，也能自己逐个节点搭新工作流。底层是 [`comfyui-mcp`](https://www.npmjs.com/package/comfyui-mcp)（v0.52.207），本包只提供配置。

## 安装

- 在 DSH 插件市场（Discover）搜索 **ComfyUI workflows** 安装；或
- 插件页 → Add plugin → 选择本目录 / 填入 npm 包名 `dsh-comfyui-mcp`；或
- 让智能体调用 `plugin_manager` → `install_bundle`，target 填 `dsh-comfyui-mcp`。

GitHub：<https://github.com/Qing8-Max/dsh-comfyui-mcp>  
npm：<https://www.npmjs.com/package/dsh-comfyui-mcp>

## 环境要求

- ComfyUI 已在本机运行（默认 `http://127.0.0.1:8188`）
- Node.js 22+，`npx` 在 PATH 中
- 需要 Node 侧或 Python 侧的本地 ComfyUI 安装路径时，按需设置 `COMFYUI_PATH`（见下）

## 连接了什么

| 项 | 值 |
|---|---|
| 服务名 | `comfyui`，工具名 `mcp__comfyui__*` |
| 目标实例 | `COMFYUI_URL`，默认 `http://127.0.0.1:8188` |
| 底层 | `npx -y comfyui-mcp@^0.52.207`，共 41 个工具 |
| 工具模式 | **compact**：常驻 3 个入口工具，其余 38 个经 `call_tool` 调用 |

## compact 还是 full

完整模式会把 41 个工具的 schema 全部塞进每次请求（约 216 KB、约 6 万 token）；compact 模式只暴露三个元工具（约 1.8 KB），**能力一个不少**：

1. `mcp__comfyui__list_tools` — 看工具清单（38 个，按分类）
2. `mcp__comfyui__describe_tool {"name":"..."}` — 取某个工具的参数说明
3. `mcp__comfyui__call_tool {"name":"...","args":{...}}` — 执行

要直接暴露全部 41 个工具，把下面配置里的 `COMFYUI_MCP_TOOL_MODE` 改为 `full`。

## 常用工具（经 call_tool 调用）

| 工具 | 用途 |
|---|---|
| `get_workflow` | `list` 列出库里的工作流；`get` / `analyze` / `query` 读某个工作流；`from_image` 从 PNG 里取回内嵌工作流；会顺手把 UI 格式转成 API 格式并报告缺失的模型 |
| `create_workflow` | `create` 从模板生成（txt2img / img2img / upscale / inpaint / controlnet / ip_adapter / 音频 / 视频）；`modify` 增删节点、改参数、连线；`validate` 干跑校验；`node_info` 查任意节点类型的输入输出 |
| `enqueue_workflow` | 提交 API 格式工作流，立刻返回 `prompt_id` |
| `queue` | 看队列、查单个任务、取消 / 清空 |
| `get_history` | 看执行结果与图片、失败原因（含 traceback 和缺失模型） |
| `visualize_workflow` | 渲染流程图、和 DSL 互转 |
| `save_workflow` | 写回 ComfyUI 工作流库 |
| `list_local_models` / `download_model` | 看已装模型 / 下载缺的模型 |
| `restart_comfyui` / `comfy_cli` | 启停 ComfyUI、调用官方 CLI |

## 自定义配置

默认已指向 `http://127.0.0.1:8188` 并以 compact 模式运行。要改 ComfyUI 地址、工具模式或安装路径，在 `C:\Users\<你>\.dsh\profiles\desktop\cordis.patch.yml`（或对应 profile）里覆盖 `mcp-comfyui` 行：

```yaml
- id: mcp-comfyui
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: comfyui
    transport: stdio
    command: npx
    args:
      - '-y'
      - 'comfyui-mcp@^0.52.207'
    env:
      COMFYUI_URL: 'http://127.0.0.1:8188'
      COMFYUI_MCP_TOOL_MODE: 'compact'      # 或 full
      # COMFYUI_PATH: 'D:/ComfyUI/ComfyUI'  # 本地工作流库 / 模型操作需要时填写
    failOnStartupError: false
    startupTimeoutMs: 30000
    toolCallTimeoutMs: 300000
```

改完重启 DSH 或等待配置重载生效。

> 本发布版不自带 ComfyUI 启动器。使用前请先启动桌面版或手动运行 ComfyUI；需要自动拉起 ComfyUI 的启动器版本不是本包的默认行为。

## 典型流程

**跑一个已保存的工作流**

```
get_workflow list → get_workflow analyze {"filename":"qwen_image_2_1文生图.json"}
→ enqueue_workflow enqueue {"workflow": <API 格式>}  （先用 create_workflow modify 改提示词/种子）
→ get_history list  取回图片
```

**自己搭一个**

```
create_workflow node_info {"node_type":"KSampler"}     ← 查节点怎么接
create_workflow create {"template":"txt2img","params":{...}}
create_workflow modify {"workflow":...,"operations":[...]}
create_workflow validate {"workflow":...}              ← 先干跑，报缺节点/缺模型/连线错误
enqueue_workflow enqueue {"workflow":...}
```

## 限制

- 需要 Node 22+；`npx` 需在 PATH 中。
- 如果 ComfyUI 不在 8188 或有独立安装目录，务必同时设置 `COMFYUI_URL` 与 `COMFYUI_PATH`，否则工作流库和模型路径会对不上。
- 生成是异步的：`enqueue_workflow` 只返回 `prompt_id`，要用 `queue` / `get_history` 轮询。
- 该服务能力很强，包括删模型、装自定义节点、下载权重；这些都会真的改动你的 ComfyUI 安装，行动前先确认。
- 每个会话都会多出 MCP 工具定义；关闭本包即可收回。

## 许可

MIT。MCP 服务来自 [`comfyui-mcp`](https://www.npmjs.com/package/comfyui-mcp)（MIT）。
