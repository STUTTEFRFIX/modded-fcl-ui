# 文档索引

| 文档 | 内容 |
|---|---|
| [../DEVELOPMENT.md](../DEVELOPMENT.md) | **持续开发与交接入口**：基线、改动边界、日常流程、验证与交接清单 |
| [WORKLOG.md](WORKLOG.md) | 工作区环境变化、实际操作、验证结果与遗留问题 |
| [20-首次启动引导/README.md](20-首次启动引导/README.md) | 首次启动引导的文案、设计、Android 实现与验证状态 |
| [21-主界面-UI/README.md](21-主界面-UI/README.md) | 主界面原型、交互、待办、设计审核与液态玻璃预览 |
| [19-UI设计规范-Design-System/README.md](19-UI设计规范-Design-System/README.md) | **UI 设计规范 V2 纸质**：色彩/字体/间距/材质/组件/布局/无障碍/实现接手/治理；含可运行 HTML 原型、截图、`design-tokens.css/json` |
| [17-模组关系图/README.md](17-模组关系图/README.md) | 需求、架构、数据流、改动文件、构建/测试、真机测试数据、限制与后续 |
| [18-参考项目-Modpack-Studio/README.md](18-参考项目-Modpack-Studio/README.md) | 关系图的设计来源、已采用/未移植的规则、参考提交与 MIT 许可署名 |
| [15-最新构建/README.md](15-最新构建/README.md) | 无地区限制构建的来龙去脉、本机 Gradle/SDK/NDK 工具链、验证记录 |
| [../BUILD.md](../BUILD.md) | 从上游 + 补丁复现 modgraph APK |
| [../CHANGELOG.md](../CHANGELOG.md) | 版本与变更记录 |
| [../THIRD_PARTY.md](../THIRD_PARTY.md) | 第三方组件、参考项目与数据来源的许可登记 |

> **UI 设计规范**是新界面的唯一视觉基准：V2 纸质（竖屏），V1 深色仅作存档。
> 设计规范目录里同时包含 HTML 原型与截图；**不是 APK**。实现进 FCL 后另按 `BUILD.md` 出包。

> `docs/17` 与 `docs/15` 来自本机工作区，里面的绝对路径（`/storage/emulated/0/...`、
> `/data/user/0/cc.codroid/...`）是构建设备上的路径，不是本仓库内的路径。
