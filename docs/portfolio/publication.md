# 公开源码与校验

[Dungeon Contract](https://github.com/lki-H/dungeon-contract)公开经过筛选的源码、配置、迁移、测试和[展示资料](demo-walkthrough.md)。代码采用 [MIT](../../LICENSE)；素材和依赖遵守各自的[许可与声明](../../THIRD_PARTY_NOTICES.md)。仓库不附带预编译 Windows 玩家包、玩家数据或本地凭据。

[公开源导出指南](public-source.md)说明如何生成和审计发布目录。导出生成的 source-export.json 记录文件及字节指纹；其中的 published 和 git_initialized 是导出时点字段。公开状态和检查结果以 GitHub 上的实际提交为准。

[GitHub Actions](https://github.com/lki-H/dungeon-contract/actions/workflows/verify.yml)检查 Windows 与 Linux 工具、前端构建、Go、隔离存储竞态和后端镜像。Unity 构建、玩家包与真人试玩的记录见[验证概览](current-status.md)。
