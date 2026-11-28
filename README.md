# AI Workspace

[English quickstart](README.en.md)

把多个 AI 客户端会用到的 MCP、技能、驱动和工作流放在一个可维护的工作区里。你可以从这里找源码、查看某个项目如何接入，并核对能力有没有在实际客户端中跑通。

## 目录

```text
ai-workspace/
├── AGENTS.md       # 给 AI 客户端的工作区入口
├── CATALOG.md      # 能力目录，记录源码、运行入口、接入和验证
├── mcp/            # MCP 服务
├── driver/         # 桌面、浏览器、设备驱动
├── skills/         # 可复用技能包
├── agents/         # 角色或子代理定义
├── tools/          # CLI、SDK 及其他共用工具
├── knowledge/      # 跨项目使用的知识资料
├── workflows/      # 跨项目自动化流程
├── hooks/          # 执行前后检查
├── integrations/   # 客户端接入说明和工具
├── getStart/       # 接入新能力的 get-start 技能
└── examples/       # 可独立运行的合成示例
```

## 设计

- **能力按复用范围归属。** 通用的能力放进工作区。依赖单个项目业务、数据、账号或权限的能力跟项目走，由项目维护者管理。
- **保留上游边界。** 第三方仓库按原目录结构单独克隆，沿用它的依赖管理、构建和测试。消费项目通过客户端支持的方式引用源码或安装产物。同一能力只需要一份维护中的源码。
- **源码、安装、运行状态和接入各有位置。** 源码放在上表的分类目录。直接运行源码时可以省去安装副本。需要自管安装时，Linux/WSL 下可在 `~/.local/share/ai-capabilities/` 放置当前可用版本，在 `~/.local/state/ai-capabilities/` 记录状态和日志，在 `~/.cache/ai-capabilities/` 放置缓存。客户端沿用自己的项目级配置入口，凭据由客户端或环境提供。
- **目录登记以证据为准。** 创建空目录、安装成功、客户端发现和实际调用是不同的状态。[CATALOG.md](CATALOG.md) 记录每一项已经完成的验证，也记录缺少的条件。一个项目接入成功，只更新该项目对应的记录。

例如，一个团队要给文档项目共用一项能力，可以先把源码放进对应分类，为文档项目接入并做一次最小调用，再把入口与结果写入目录。这个项目的业务规则和凭据仍由项目自己维护。

## 快速开始

在 Linux 或 WSL 中使用 Git、Python 3.9+ 和支持符号链接的文件系统。从本仓库的克隆根目录执行以下命令。示例无需安装 AI 客户端，也无需登录。

```sh
workspace="$(pwd -P)"
demo="$(mktemp -d "$workspace/examples/.local-demo.XXXXXX")"
cp "$workspace/examples/hello-cli/check" "$demo/check"
git init -q "$demo"

"$workspace/integrations/connect-project" "$demo"
"$workspace/integrations/connect-project" --apply "$demo"
(cd "$demo" && ./check)
```

第一条接入命令只预览。第二条在示例子仓库里创建 `.agents/skills/get-start` 并为 `AGENTS.md` 添加工作区文档链接。最后一条运行示例 CLI，预期输出 `hello from ai-workspace`。

接入自己的能力时，先读[能力目录](CATALOG.md)，再走 [get-start](getStart/SKILL.md) 的调查、接入和验证流程。需要在客户端发现或调用技能时，参阅[接入说明](integrations/README.md)。
