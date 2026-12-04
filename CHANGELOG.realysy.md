# realysy 的工作记录

维护者在本项目的主要工作，按 PR 归类；时间取 PR 创建到合并/关闭。每项控制在 500 字内。

## 修复卡片内联追问框点击即消失（PR #99）

- **简介**：修复思维卡片上的内联追问输入框一被点击就消失的问题。2026-11-26 至 2026-11-28，分支 `fix/inline-followup-click`，[PR #99](https://github.com/chenxiachan/thoughtdag/pull/99)（已合并）。
- **工作项/核心结论**：原渲染条件是「节点未被选中」，而点击输入框会冒泡到卡片并选中节点，导致输入框在光标下卸载；侧栏关闭时也没有替代入口。改为仅当侧栏正展示同一节点时才隐藏，并阻止输入框内的点击/双击冒泡，输入与选词都恢复正常。
- **核心技术点**：React 事件冒泡与条件渲染的竞态；把「节点被选中」与「侧栏占用输入区」拆成两个状态（`panelOwnsComposer`）。

## 将 zod 声明为直接依赖（PR #100）

- **简介**：把代理与托管函数直接使用的 `zod` 从传递依赖改为显式依赖。2026-11-26 至 2026-11-28，分支 `fix/zod-direct-dependency`，[PR #100](https://github.com/chenxiachan/thoughtdag/pull/100)（已合并）。
- **工作项/核心结论**：`server.mjs` 与托管函数都 `import 'zod'`，但此前只靠 AI SDK 的 peer 依赖被提升安装；在 pnpm 隔离布局下 `node server.mjs` 直接报找不到包。把 `zod ^4.3.6`（即锁文件已解析的版本）写入 `package.json` 与锁文件根条目，npm 下解析结果不变。
- **核心技术点**：直接依赖与传递/peer 依赖的区别；锁文件同步；用 `npm ci --dry-run` 验证一致性。

## 自定义决策端点支持指定模型 ID（PR #102）

- **简介**：让自定义 System One 端点可以填写模型 ID。2026-11-30 至 2026-12-01，分支 `feat/judge-custom-model`，[PR #102](https://github.com/chenxiachan/thoughtdag/pull/102)（已合并）。
- **工作项/核心结论**：`wireFor()` 此前把 custom provider 的 `model` 硬编码为 `jev-latest`，自建服务若用别的 id 就无法寻址。设置页新增可选「Model ID」，填入后作为请求体 `model`，留空仍为 `jev-latest`；中英文案与文档同步，宿主侧主题标注读取同一请求体，自动跟随。
- **核心技术点**：请求体构造集中化；配置经 ui-store 持久化；默认值保证向后兼容。

## 为 noul 判断问题补齐 true/false 判据（PR #103）

- **简介**：为 `noul` 类型判断问题补上缺失的 `criteria`。2026-11-30 至 2026-12-02，分支 `fix/noul-criteria`，[PR #103](https://github.com/chenxiachan/thoughtdag/pull/103)（已关闭，未合入上游；改动保留在 `personal`/`main`）。
- **工作项/核心结论**：协议中 `noul` 的 `criteria` 可选，但部分严格服务端要求 `{"true": …, "false": …}`，缺失即拒绝，导致判断器自检和真实决策全部失败。在传输层统一补默认判据，覆盖记忆准入、时效、主题匹配、召回相关性、术语纠正与设置页 Test 等所有调用点。
- **核心技术点**：在 `wireFor` 之前用单一收口 `withNoulCriteria` 做默认化，避免逐调用点修改。

## 一条命令同时启动代理与前端（PR #108）

- **简介**：为从源码运行提供单命令启动。2026-12-01 至 2026-12-03，分支 `feat/dev-vite-server`，[PR #108](https://github.com/chenxiachan/thoughtdag/pull/108)（已合并）。
- **工作项/核心结论**：从源码运行原本要开两个终端，只启动 Vite 时前端会自己应答 API 请求，页面不可用。新增 `npm run dev:vite-server`，同时拉起 `server.mjs` 与 Vite：`PORT` 默认 3001 并同步 `VITE_API_BASE`，`--` 之后的参数透传给 Vite，支持 `VITE_PORT`/`VITE_STRICT_PORT`，任一进程退出即停另一个；README 与 CONTRIBUTING 同步。
- **核心技术点**：`child_process.spawn` 与环境优先级（shell → `.env` → 默认值）；`SIGINT`/`SIGTERM` 转发与子进程清理。

## 按模型声明并在每次提问时选择思考模式（PR #113）

- **简介**：新增可配置的思考模式。2026-12-03 至 2026-12-04，分支 `feat/thinking-mode`，[PR #113](https://github.com/chenxiachan/thoughtdag/pull/113)（开放）。
- **工作项/核心结论**：各处输入（落地页、侧栏、卡片内联、问题编辑器、新提问卡片）统一提供「关闭/默认/强度」选择，默认不向请求加字段；未声明模型也显示按钮（默认态），可直达「设置此模型…」。模型列表每行可声明支持与否、强度、默认模式与强度、开/关追加的 JSON（`{level}` 换成所选强度）；选择按模型记忆并快照到节点。
- **核心技术点**：内置族识别与用户声明合并；JSON 校验（原型键、保留键、4 KB）前端/代理/Worker 三道过滤；compat 通道经 `providerOptions` 原样合并，原生通道按文档映射；目录默认模型经 `defaultModelId` 注入 ui-store 供快照解析（选择器对默认模型存 null，曾致强度丢失），`test-thinking` 覆盖。
