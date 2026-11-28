# 能力目录

| 能力 | 类别／用途 | 源码 | 运行入口 | 接入与验证 |
|---|---|---|---|---|
| get-start | 识别并接入已克隆的能力 | [getStart/](getStart/) | 工作区的 `.agents/skills/get-start` 或通过子仓库接入工具引用 | 模板提供技能入口。实际发现与调用在消费客户端验证。[接入说明](integrations/README.md) |
| Hello CLI | 教学示例，运行一个本地命令 | [examples/hello-cli/](examples/hello-cli/) | 示例项目中的 `./check` | 本地命令应输出 `hello from ai-workspace`。[快速开始](README.md#快速开始) |

添加自己的能力时，登记能力用途、源码或上游链接、实际运行入口、消费项目和客户端。验证后补上日期、命令、结果以及当前可用范围。第三方上游可以先记录为候选，安装和接入状态随实际验证更新。
