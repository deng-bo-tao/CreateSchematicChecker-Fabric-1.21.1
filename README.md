# 机械动力：蓝图效验（Create: Schematic Checker）— Fabric 1.21.1 移植版

基于上游 [Create-SchematicChecker](https://github.com/duckgun13476/Create-SchematicChecker) `forge-combined-main` 分支
（提交 `2c392dd`，版本 `3.34.78`）移植到 **Minecraft 1.21.1 / Fabric**，目标环境为本机
Create Fabric 6.0.x 非官方移植版（6.0.10.10）。

源码仓库：<https://github.com/deng-bo-tao/CreateSchematicChecker-Fabric-1.21.1>

## 版本规则

- 每次更新都必须递增版本号（`gradle.properties` 的 `mod_version_base` / 版本后缀），并同步 `fabric.mod.json`、jar 文件名、`release/`、`SHA256SUMS.txt` 与 README/CHANGELOG。

## 文件

- `CreateSchematicChecker-3.34.78-6.0-fabric-1.21.1.jar` — 成品（478,703 字节）
- SHA-256：`D51594A0EFC4DD7F935EBF6810ACA1F40B24AB3564824ED0ADFAC7345B1E4E96`
- `SHA256SUMS.txt`、`LICENSE.txt`
- `测试记录.md`、`测试证据/`
- 本地源码：`E:\AI使用\create-schematicchecker-fabric-1.21.1`

## 运行要求

| 组件 | 要求 |
| --- | --- |
| Minecraft | 1.21.1 |
| Fabric Loader | ≥ 0.19.1（实测 0.19.5） |
| Fabric API | ≥ 0.116.19+1.21.1 |
| Create | Fabric 6.0.x（实测 Create Fabric 6.0.10.10 移植版） |
| TorqueAPI | 已内嵌 1.21.1 Fabric 1.3.3（无需单独安装） |

## 安装

1. 关闭游戏。
2. 把 `CreateSchematicChecker-3.34.78-6.0-fabric-1.21.1.jar` 放入游戏实例的 `mods` 文件夹。
3. 启动游戏。首次启动会生成 `config/CSC/config.toml`、`config/CSC/user_rule.json`。
4. 修改配置后可在游戏内执行 `/csc reload`，或重启服务器/客户端。

已同步安装到本机 `1.21.1-Fabric机械动力` 实例（重启游戏后生效）。

## 移植内容

- 补全上游 `project/fabric/1.21.1-6.0.x` 草稿模块，并将 `common` 与 Fabric 1.21.1 平台层合并为独立工程
  （原根 `settings.gradle` 未包含该模块，且上游草稿内容不完整）。
- 使用独立 Fabric Loom 1.11.8 构建（Gradle 8.14、Java 21），本地映射 `mappings/mojmap.jar`，
  本地 Create Fabric 6.0.10.10 移植 jar 作为依赖。
- 内嵌 TorqueAPI 1.21.1 Fabric 1.3.3，用户不需要额外安装 TorqueAPI。
- 按 1.21.1 API 更新 Fabric 平台层：
  - `FilterScreenPacketMixin`：`ItemStack.parseOptional` / `isSameItemSameComponents`。
  - `SchematicUploadPacketMixin`、`handleFinishedUploadMixin`、`ChainConveyorRidingPacketMixin` 改用 1.21.1 可用的方法/映射。
  - `OpenEndedPipeMixin` 改用 `porting_lib_ufo` 的 `FluidStack` / `TransactionCallback`。
  - `CopycatRequirementMixin` 适配当前 Create 的 `SchematicWorld` 与 1.21.1 的
    `BlockEntity.saveWithoutMetadata(RegistryAccess)`，并加入上游 `common/src/create6` 的 `CopycatMaterials`。
  - 修正 `pack.mcmeta` 为 1.21.1 资源格式 34，消除“资源包不兼容”警告。
- 保留上游全部现有检查逻辑（传送带、链式传动轮、机械手、过滤器、储罐、剪贴板、Copycat、实体等）。

## 已知限制（诚实说明）

- 上游 1.20.1 Fabric 的 `RadialWrenchMenuSubmitPacketMixin` 未移植：本机 Create Fabric 6.0.10.10
  移植基座中没有 `RadialWrenchMenuSubmitPacket` 类（该防护项不适用）；`config.toml` 中对应开关保留但无效。
- `OpenEndedPipeMixin` 去掉了依赖 `FlowingFluidAccessor` 的额外 `getNewLiquid` 检查（本机 Create
  移植基座没有该类）；保留 Quark 熔岩流体化防复制的主检查逻辑。
- `/csc scan` 系列批量扫描命令在 Fabric 下会报
  `EnvironmentBridge is not implemented for this TorqueAPI layer`（TorqueAPI 1.3.3 和 1.4.0 的 Fabric
  Platform 都没有实现 `environment()`）；这是上游 TorqueAPI Fabric 层的限制，不影响启动、配置、命令注册与普通蓝图校验流程。
- 尚未做完整的“恶意蓝图 GUI 上传”端到端安全测试（无现成漏洞样本）；已完成编译、服务端/客户端启动、
  `/csc` 命令与 `csc reload`、配置生成/写回验证。

## 构建

```powershell
# 在项目根目录（E:\AI使用\create-schematicchecker-fabric-1.21.1）下，需要 JDK 21
.\gradlew.bat remapJar
```

产物：`build/libs/CreateSchematicChecker-3.34.78-6.0-fabric-1.21.1.jar`。

## 许可与致谢

- 上游作者 Pink_Cats 及 Create: Schematic Checker 贡献者；原项目许可 GNU LGPL 3.0（见 `LICENSE.txt`）。
- Create Fabric 6.0.10.10 非官方 1.21.1 移植基座由本机 Create 移植工程提供。
- 本移植仅补齐 1.21.1 Fabric 构建与平台胶水，安全扫描规则沿用上游 3.34.78。
