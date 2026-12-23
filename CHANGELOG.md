# CHANGELOG

## 3.34.78-6.0-fabric-1.21.1（2026-12-24）

首个 Minecraft 1.21.1 / Fabric 移植构建：

- 新项目仓库：<https://github.com/deng-bo-tao/CreateSchematicChecker-Fabric-1.21.1>
- 基于上游 `forge-combined-main` 提交 `2c392dd`（3.34.78）。
- 补全 `project/fabric/1.21.1-6.0.x`：接入 `common/src/create6`，补回 `ChainRidingState`、`FilterScreenPacketMixin`、
  `SchematicUploadPacketMixin`、`CopycatRequirementMixin`、Fabric 1.21.1 mixin 配置与 `pack.mcmeta`(34)。
- 以 1.21.1 API 更新过滤器/上传/链式传动轮/OpenEndedPipe/Copycat 相关代码。
- 内嵌 TorqueAPI 1.21.1 Fabric 1.3.3。
- 独立 Fabric Loom 1.11.8 构建配置；依赖本地 Create Fabric 6.0.10.10 移植 jar。
- 未移植 `RadialWrenchMenuSubmitPacketMixin`（当前 Create Fabric 6.0.10.10 基座无该类）。
- 验证：Gradle 编译/remap 成功；服务端启动成功、模组加载、CSC 命令与配置重载正常；隔离客户端可连接进入。
- 版本规则：每次后续更新都必须递增版本号，并同步 `gradle.properties`、`fabric.mod.json`、jar 文件名、`release/`、`SHA256SUMS.txt` 与文档。
