# 工作日志

> 只记录实际操作和验证结果。新记录追加在上方；计划与待办必须明确标注，不能写成已完成。

## 2026-12-02 · 工作区恢复与交接整理

### 基线

- 工作区：`/sdcard/fcl_ui`。
- 远程：`https://github.com/STUTTEFRFIX/modded-fcl-ui.git`。
- 分支：`main`。
- 提交：`acf846ab29183f9ddce0753bed2afdf08345132e`（`docs(ui): 添加液态玻璃主界面改版预览`）。

### 已完成

- 从 GitHub 获取项目；网络多次中断后，按文件下载并依据 Git blob SHA-1 校验当前提交的 1898 个文件。
- 补齐 `main` 的完整提交历史；`git rev-parse --is-shallow-repository` 返回 `false`。
- 保留 `blob:none` 部分克隆配置；当前版本文件已在本机，旧版本内容可在需要时从远程获取。
- 删除失败下载留下的 3 个 `.git/objects/pack/tmp_pack_*` 临时包，释放约 44 MiB；`git count-objects` 不再报告 garbage。
- 恢复 Git 自动维护配置，不再保留临时设置的 `gc.auto=0`。
- 新增 `DEVELOPMENT.md`，统一开发、验证、文档和交接流程。
- 更新根目录与 `docs/` 的文档索引，并建立本工作日志。

### 验证

- 当前版本 1898 个受跟踪文件均已按 Git 对象校验和核对。
- 整理文档前，`git status --short --branch` 显示 `## main...origin/main`，没有源码改动。
- 当前 Ubuntu 环境的 `PATH` 中没有 Java；`source/local.properties` 不存在。
- `BUILD.md` 中记录的 cccODroid Gradle、JDK、SDK、NDK 绝对路径在当前环境不可访问。
- 本次只整理仓库与文档，**未编译 APK、未运行单元测试、未做真机验证**。

### 待办

- 本次新增和修改的文档尚未提交；配置本仓库的 Git 用户身份后再提交。
- 需要构建时，按 `BUILD.md` 在 ext4 构建副本中准备可用的 JDK 21、Android SDK、NDK r27 和 Gradle。
- `scripts/rebuild.sh` 使用旧目录布局，复用前需要核对并修正路径；本次未执行该脚本。
