# 持续开发与交接

> 目的：让下一位开发者能先确认基线，再修改、验证、记录和交接，而不必依赖上一次对话。
> 最近核对：2026-12-02。

## 1. 当前基线

| 项 | 状态 |
|---|---|
| 本地工作区 | `/sdcard/fcl_ui` |
| 远程仓库 | `https://github.com/STUTTEFRFIX/modded-fcl-ui.git` |
| 当前分支 | `main`，跟踪 `origin/main` |
| 本次整理基线 | `acf846ab29183f9ddce0753bed2afdf08345132e` |
| Git 历史 | 已补齐 `main` 历史；仓库使用 `blob:none` 部分克隆，旧版本文件内容按需获取 |
| 当前源码 | `source/` 是工作树快照，不等于发布 APK 的唯一构建来源 |
| 发布复现 | 干净上游 + `patches/`，严格按 `BUILD.md` |
| 当前环境构建能力 | 当前 `PATH` 无 Java，既有 cccODroid 工具链路径不可达；本次未编译、未运行测试 |

接手时不要只看目录是否存在，还要先运行：

```bash
cd /sdcard/fcl_ui
git status --short --branch
git log -1 --oneline
```

## 2. 阅读顺序

1. [`README.md`](README.md)：项目功能、仓库结构和发布版本。
2. [`BUILD.md`](BUILD.md)：两种源码基线、补丁顺序、构建与测试命令。
3. [`patches/README.md`](patches/README.md)：补丁边界和冲突处理。
4. [`docs/README.md`](docs/README.md)：全部专题文档入口。
5. 如果做 UI，再读：
   - [`docs/19-UI设计规范-Design-System/05-implementation-handover.md`](docs/19-UI设计规范-Design-System/05-implementation-handover.md)：视觉实现约束与验证矩阵；
   - [`docs/20-首次启动引导/README.md`](docs/20-首次启动引导/README.md)：引导的实现与验证状态；
   - [`docs/21-主界面-UI/README.md`](docs/21-主界面-UI/README.md)：主界面原型、待办与未决设计。
6. 最近一次环境变化和已验证事项见 [`docs/WORKLOG.md`](docs/WORKLOG.md)。

## 3. 改动边界

- `source/` 已包含模组关系图，**不要重复应用** `feature-mod-graph.patch`。
- 发布 APK 使用上游 + 补丁的基线；不要把 `source/` 中的插帧/垫片实验意外混入发布包。
- 修改影响发布源码时，必须同步更新对应补丁或明确新的构建基线。只改 `source/` 不会自动让发布流程可复现。
- UI 实现遵循 `docs/19` 的 token 和治理流程；原型中的“有意偏差”必须在专题文档中登记。
- 不提交 `local.properties`、签名密钥、APK、构建目录或个人 IDE 配置。现有 `.gitignore` 已覆盖常见产物。
- `scripts/rebuild.sh` 是特定 cccODroid 环境的历史脚本；其中默认源码路径和补丁路径属于旧布局，运行前必须核对，不要直接当作通用构建入口。

## 4. 本地工作区约定

### 编辑与构建分离

当前仓库在手机共享存储 `/sdcard`，适合编辑和版本管理，**不适合直接运行 Gradle**。构建副本必须放在应用私有的 ext4 目录，具体路径和命令以 `BUILD.md` 为准。

当前文件系统不保留可执行位和符号链接语义，因此 Git 配置中有：

```text
core.filemode=false
core.symlinks=false
```

`source/gradlew` 在 Git 中记录为可执行文件，但在 `/sdcard` 上可能没有执行权限。不要为了“修复”它而提交文件模式改动；在构建副本中使用 `BUILD.md` 指定的 Gradle，或通过 `sh gradlew` 调用包装脚本。

### 本机配置与密钥

- `source/local.properties` 当前不存在；样例位于 `scripts/local.properties.example`。
- 样例包含特定设备的绝对路径，复制后必须按实际工具链修改。
- 首次提交前，在本仓库配置自己的身份，不要使用他人的身份：

```bash
git config user.name "你的名字"
git config user.email "你的邮箱"
```

## 5. 开始一个新任务

以下流程用于从 `main` 开新分支；已有未提交改动时先确认归属，不要直接切分支或拉取。

```bash
cd /sdcard/fcl_ui
git status --short --branch
git fetch origin main
git switch main
git pull --ff-only
git switch -c feature/<任务名>
```

开发过程中保持小改动，并先查看依赖和既有实现。至少执行：

```bash
git diff --check
git status --short
git diff --stat
```

构建和单元测试按 `BUILD.md` 执行。记录实际运行的命令、结果和未覆盖项；没有运行的验证不能写成“通过”。

提交时按文件明确暂存，避免误收大型产物或本机文件：

```bash
git add <明确文件>
git commit -m "<类型>: <具体改动>"
```

## 6. 完成与交接标准

每个任务结束或交给下一位开发者前，必须回答清楚：

- [ ] 基于哪个提交、在哪个分支工作？
- [ ] 改了哪些文件，影响哪个功能或发布基线？
- [ ] 是否改了 `source/` 与补丁之间的一致性？
- [ ] 实际运行了哪些构建、测试或真机验证？结果是什么？
- [ ] 哪些验证没有运行，阻塞原因是什么？
- [ ] 是否更新了对应专题文档；发布变更是否更新 `CHANGELOG.md`？
- [ ] 是否还有未提交文件、临时产物或密钥？它们是否有意保留？
- [ ] 是否在 `docs/WORKLOG.md` 追加了一条真实记录？

最终用以下命令核对：

```bash
git diff --check
git status --short --branch
```

## 7. 文档分工

- `DEVELOPMENT.md`：稳定的开发流程、边界和交接标准。
- `docs/WORKLOG.md`：按日期追加环境变化、实际操作、验证结果和遗留问题。
- `docs/<专题>/README.md`：需求、设计决策、实现细节与专项验证。
- `CHANGELOG.md`：面向版本的变更，不代替日常工作日志。

交接时应优先补齐事实和未决项，不要把计划写成已完成，也不要只写“已修复”“已测试”而没有范围和结果。
