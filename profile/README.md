# 来自一点社区的爱，驱动自 Gemini 4 Carbon

**A little love from the community, powered by Gemini 4 Carbon**

欢迎来到 `community-love-forall`！  
这里是由 Minecraft 社区玩家 / 服主（[`@rianfalltwilight-lab`](https://github.com/rianfalltwilight-lab)）发起的非商业公益开源互助空间：趁着富余的 **Gemini 4 Carbon** 算力额度，去发掘社区里早期、小而美的开源项目（当前聚焦 **Minecraft 1.21.1 NeoForge** 生态），帮维护者定位并修复真实 Bug、崩溃与性能瓶颈。

> **我们的原则 / Principles**
> - **只做真实、高价值的改进**：聚焦可复现的 Bug、崩溃、内存泄露与热路径性能问题，不发水 PR。
> - **本地编译与测试先行**：每一份改动都在本地通过 JDK 21 编译/测试验证后再提交。
> - **完全透明与尊重维护者**：所有 PR 均明确说明由 AI 辅助完成；如有打扰非常抱歉，维护者随时可以关闭或提出修改建议。

---

## Minecraft 1.21.1 NeoForge 社区贡献记录（累计 70 个正式 PR）

### Batch 14–15（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`Reijin2312/BetterEnd-New-Dawn`](https://github.com/Reijin2312/BetterEnd-New-Dawn) | [`community-love-forall/BetterEnd-New-Dawn`](https://github.com/community-love-forall/BetterEnd-New-Dawn) | [PR #132](https://github.com/Reijin2312/BetterEnd-New-Dawn/pull/132) | 修复 Issue #128：补齐 `EndDataMapProvider` 并生成全部 111 个物品 1:1 对齐的 `neoforge/data_maps/item/compostables.json`（附实机 GameTest） | JDK 21 `:runData` + `:jar` + `:runGameTestServer` |
| 2 | [`Pocky-l/dhturbo`](https://github.com/Pocky-l/dhturbo) | [`community-love-forall/dhturbo`](https://github.com/community-love-forall/dhturbo) | [PR #10](https://github.com/Pocky-l/dhturbo/pull/10) | 修复 `WorkerPool.WORKERS` 永久滞留已回收 `ForkJoinWorkerThread` 线程对象并在 `urgent()` 遍历死线程 | JDK 21 `:common:compileJava :neoforge:build` |
| 3 | [`hammertater/treechop`](https://github.com/hammertater/treechop) | [`community-love-forall/treechop`](https://github.com/community-love-forall/treechop) | [PR #366](https://github.com/hammertater/treechop/pull/366) | 修复 Issue #365：2 像素细木头在 `chops.isEmpty()` 时返回 `ChopResult.IGNORED` 避免无限拦截并空耗斧子耐久 | JDK 21 `:shared:compileJava :neoforge:compileJava` |
| 4 | [`Bivrik/FancyToasts`](https://github.com/Bivrik/FancyToasts) | [`community-love-forall/FancyToasts`](https://github.com/community-love-forall/FancyToasts) | [PR #76](https://github.com/Bivrik/FancyToasts/pull/76) | 修复 Jade 隐藏误调 `tryEnable()`、`clear()` 未退订动画监听器导致泄露、以及两个 Mixin 早期初始化空指针风险 | JDK 21 `:common/:neoforge:jar` |
| 5 | [`zentixua/incoming`](https://github.com/zentixua/incoming) | [`community-love-forall/incoming`](https://github.com/community-love-forall/incoming) | [PR #918](https://github.com/zentixua/incoming/pull/918) | 修复 Issue #523：`VoxyIngest` 接收远距废墟/焦土切片后同步更新 `LssTerrain` 目标地图（附 `LssVoxySyncTest` 回归测试） | JDK 21 `gradlew assemble test`（0 警告） |

### Batch 13–14（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`OpenMineToMesh/MineToMesh`](https://github.com/OpenMineToMesh/MineToMesh) | [`community-love-forall/MineToMesh`](https://github.com/community-love-forall/MineToMesh) | [PR #3](https://github.com/OpenMineToMesh/MineToMesh/pull/3) | 优化 `BlockModelExtractor` 与 `CoplanarQuadLayering` 热路径分配并修复 `WandPayloads` 未归一化导出名（附新增单测） | JDK 21 `gradlew test build` |
| 2 | [`zh5112/AE2-Recent-Search`](https://github.com/zh5112/AE2-Recent-Search) | [`community-love-forall/AE2-Recent-Search`](https://github.com/community-love-forall/AE2-Recent-Search) | [PR #2](https://github.com/zh5112/AE2-Recent-Search/pull/2) | 消除每帧历史列表复制、短路索引 0 冗余同步写盘并实现原子保存与健壮 JSON 解析 | JDK 21 `gradlew build` |
| 3 | [`Fodoth-jinzi89/NeoGuanNiao`](https://github.com/Fodoth-jinzi89/NeoGuanNiao) | [`community-love-forall/NeoGuanNiao`](https://github.com/community-love-forall/NeoGuanNiao) | [PR #7](https://github.com/Fodoth-jinzi89/NeoGuanNiao/pull/7) | 修复 `BirdBathBlockEntity` 仅在构造函数 `level == null` 时注册导致鸟浴盆吸引功能完全失效 | JDK 21 `:common/:neoforge/:fabric` |
| 4 | [`yabo083/Touhou-Maid-Affection`](https://github.com/yabo083/Touhou-Maid-Affection) | [`community-love-forall/Touhou-Maid-Affection`](https://github.com/community-love-forall/Touhou-Maid-Affection) | [PR #17](https://github.com/yabo083/Touhou-Maid-Affection/pull/17) | 修复 `KissMaidHandler` 时间回拨时冷却 Map 脱钩导致冷却被绕过及未来 Buff 时间戳未清理（附新增 4 条单测） | JDK 21 `compileJava test`（235 条单测全通过） |
| 5 | [`Luligabi1/YetAnotherIndustrialization`](https://github.com/Luligabi1/YetAnotherIndustrialization) | [`community-love-forall/YetAnotherIndustrialization`](https://github.com/community-love-forall/YetAnotherIndustrialization) | [PR #29](https://github.com/Luligabi1/YetAnotherIndustrialization/pull/29) | 修复 Issue #27：物品充能器改用 `EnergyApi.ITEM` + `EnergyStorageUtil.move`，解决无法识别充电物品与每 tick 吞电 | JDK 21 `gradle build` |
| 6 | [`jacksonhardaway/etched`](https://github.com/jacksonhardaway/etched) | [`community-love-forall/etched`](https://github.com/community-love-forall/etched) | [PR #241](https://github.com/jacksonhardaway/etched/pull/241) | 修复 Issue #223：收音机主线程永久卡死（`AsyncInputStream` EOF 死循环、`AudioSource` 15 秒超时、流打开移出主线程） | JDK 21 `gradle build` + 5/5 独立测试 |
| 7 | [`mrh0/createaddition`](https://github.com/mrh0/createaddition) | [`community-love-forall/createaddition`](https://github.com/community-love-forall/createaddition) | [PR #1204](https://github.com/mrh0/createaddition/pull/1204) | 修复 Issue #1193：模块化蓄电池向上扩展时共享 `energyCapability` 别名被清空导致电量消失（分离 `energyStorage` 与代理能力） | JDK 21 `gradle build` |

### Batch 11–12（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`Creators-of-Locomotion/Create-Loconautics`](https://github.com/Creators-of-Locomotion/Create-Loconautics) | [`community-love-forall/Create-Loconautics`](https://github.com/community-love-forall/Create-Loconautics) | [PR #316](https://github.com/Creators-of-Locomotion/Create-Loconautics/pull/316) | 修复 Issue #306：`ServerUseReachMixin` 在 Netty IO 线程调 `getBlockState` 引发的服务端死锁，后移至 `ensureRunningOnSameThread` 之后 | JDK 21 `gradle build` + `javap -c` 核验 |
| 2 | [`Antop90fr1/AdvancedWeather1.21.1`](https://github.com/Antop90fr1/AdvancedWeather1.21.1) | [`community-love-forall/AdvancedWeather1.21.1`](https://github.com/community-love-forall/AdvancedWeather1.21.1) | [PR #22](https://github.com/Antop90fr1/AdvancedWeather1.21.1/pull/22) | 修复 Issue #16：为 `SeasonHooksServerMixin` 与 `SeasonHooksClientMixin` 的 `@Pseudo` 注入补齐 `require = 0`，解决季节桥接模组崩溃 | JDK 21 `gradlew build` |
| 3 | [`lucaargolo/charta`](https://github.com/lucaargolo/charta) | [`community-love-forall/charta`](https://github.com/community-love-forall/charta) | [PR #32](https://github.com/lucaargolo/charta/pull/32) | 修复 Issue #31：点击空卡槽触发 `NoSuchElementException` 崩溃，补齐 `DrawSlot`/`SolitaireGame`/`CardSlot`/`Payload` 判空与越界校验 | JDK 21 `:common/:neoforge/:fabric` |
| 4 | [`Pocky-l/Mekanism-MoreSolarPanels`](https://github.com/Pocky-l/Mekanism-MoreSolarPanels) | [`community-love-forall/Mekanism-MoreSolarPanels`](https://github.com/community-love-forall/Mekanism-MoreSolarPanels) | [PR #15](https://github.com/Pocky-l/Mekanism-MoreSolarPanels/pull/15) | 修复 `SolarHumSounds` 关音效/超距/消音升级后未停止循环音效导致的 OpenAL 通道泄露及卸载/登出清理 | JDK 21 `gradlew build` |
| 5 | [`ForgeStove/CreateCyberGoggles`](https://github.com/ForgeStove/CreateCyberGoggles) | [`community-love-forall/CreateCyberGoggles`](https://github.com/community-love-forall/CreateCyberGoggles) | [PR #121](https://github.com/ForgeStove/CreateCyberGoggles/pull/121) | 将 `TooltipComponentUtil` 6 个静态强引用 `IdentityHashMap` 替换为 Guava `weakKeys()` 线程安全 Map，消除 JEI/EMI/Jade 探测内存泄露 | JDK 21 `gradle build` |
| 6 | [`Ellpeck/ActuallyAdditions`](https://github.com/Ellpeck/ActuallyAdditions) | [`community-love-forall/ActuallyAdditions`](https://github.com/community-love-forall/ActuallyAdditions) | [PR #1534](https://github.com/Ellpeck/ActuallyAdditions/pull/1534) | 修复 Issue #1529：发酵桶管道灌入不同合法流体时被误转为已有流体，并补齐 `onContentsChanged` 调 `setChanged()` | JDK 21 `gradlew build` |
| 7 | [`lhy512103/MEST`](https://github.com/lhy512103/MEST) | [`community-love-forall/MEST`](https://github.com/community-love-forall/MEST) | [PR #11](https://github.com/lhy512103/MEST/pull/11) | 复用 `PatternAccessSession.chunk()` 临时 Netty 缓冲区并懒分配 delta `Int2ObjectArrayMap`，消除大型 AE2 基地千次缓冲分配 | JDK 21 `gradlew build test` + `:checkRuntimeProfiles` |
| 8 | [`Grovymon/Create-Give-Me-FPS`](https://github.com/Grovymon/Create-Give-Me-FPS) | [`community-love-forall/Create-Give-Me-FPS`](https://github.com/community-love-forall/Create-Give-Me-FPS) | [PR #18](https://github.com/Grovymon/Create-Give-Me-FPS/pull/18) | 修复 `CreateOcclusionController` 与 Entity Culling 后台线程并发修改 `IdentityHashMap`/Flywheel 视觉队列的竞态崩溃与已移除方块实体泄露 | JDK 21 `gradlew test build` |

### Batch 10（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`przemykomo/simple-planes`](https://github.com/przemykomo/simple-planes) | [`community-love-forall/simple-planes`](https://github.com/community-love-forall/simple-planes) | [PR #245](https://github.com/przemykomo/simple-planes/pull/245) | 修复 Issue #243：`PlaneItemColors` 与 `PlaneRenderer` 在模组方块缺少南向面片时 `.getFirst()` 抛 `NoSuchElementException` 崩溃 | JDK 21 `gradle build` |
| 2 | [`ochotonida/some-assembly-required`](https://github.com/ochotonida/some-assembly-required) | [`community-love-forall/some-assembly-required`](https://github.com/community-love-forall/some-assembly-required) | [PR #91](https://github.com/ochotonida/some-assembly-required/pull/91) | 修复 Issue #87：空三明治方块空手右键触发 `NoSuchElementException` 崩溃（`useWithoutItem` 与 `dropLast` 防护） | JDK 21 `gradle assemble` |
| 3 | [`timplay33/Create-Mobile-Packages`](https://github.com/timplay33/Create-Mobile-Packages) | [`community-love-forall/Create-Mobile-Packages`](https://github.com/community-love-forall/Create-Mobile-Packages) | [PR #381](https://github.com/timplay33/Create-Mobile-Packages/pull/381) | 修复 Issue #371：便携库存报价器重启后丢失全部过滤器 NBT（`OPTIONAL_CODEC` + 网络同步 + 快捷键菜单状态水合） | JDK 21 `gradle build` |
| 4 | [`Crossroads-Development/Crossroads`](https://github.com/Crossroads-Development/Crossroads) | [`community-love-forall/Crossroads`](https://github.com/community-love-forall/Crossroads) | [PR #370](https://github.com/Crossroads-Development/Crossroads/pull/370) | 修复 Issue #316：传送门指数级复制多碰撞箱 `PartEntity` 实体，补齐 `PartEntity` 过滤与跨维度传送防护 | JDK 21 `compileJava test jar` |
| 5 | [`desht/ModularRouters`](https://github.com/desht/ModularRouters) | [`community-love-forall/ModularRouters`](https://github.com/community-love-forall/ModularRouters) | [PR #318](https://github.com/desht/ModularRouters/pull/318) | 修复 Issue #311：安装消音升级时 `BlockUtil.tryPlaceAsBlock` 仍广播原版方块放置音效 | JDK 21 `compileJava compileTestJava jar` |

### Batch 8–9（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`Toswapxedzur/createaddon`](https://github.com/Toswapxedzur/createaddon) | [`community-love-forall/createaddon`](https://github.com/community-love-forall/createaddon) | [PR #3](https://github.com/Toswapxedzur/createaddon/pull/3) | 修复 Issue #1：专用服务端启动 `NoClassDefFoundError`（迁移 `LabwareBlockItem` 客户端渲染扩展至 `RegisterClientExtensionsEvent`） | JDK 21 `gradlew build` + `javap -v` 字节码审计 |
| 2 | [`sadeast69/ScorchedGunsNeoforge`](https://github.com/sadeast69/ScorchedGunsNeoforge) | [`community-love-forall/ScorchedGunsNeoforge`](https://github.com/community-love-forall/ScorchedGunsNeoforge) | [PR #70](https://github.com/sadeast69/ScorchedGunsNeoforge/pull/70) | 修复 Issue #69：Winnie 步枪弹壳型号由 `medium_copper_casing` 修正为 `small_copper_casing` | JSON 校验 + JDK 21 `gradlew build` |
| 3 | [`sadeast69/ScorchedGunsNeoforge`](https://github.com/sadeast69/ScorchedGunsNeoforge) | [`community-love-forall/ScorchedGunsNeoforge`](https://github.com/community-love-forall/ScorchedGunsNeoforge) | [PR #71](https://github.com/sadeast69/ScorchedGunsNeoforge/pull/71) | 修复外骨骼重生后冷却锁死、补齐 `ServerStoppedEvent` 清理并更新 `BeamHandlerCommon` 至 `c:glass_blocks` | JDK 21 `gradlew build` |
| 4 | [`Ayoshiko/productive-bees-genesis`](https://github.com/Ayoshiko/productive-bees-genesis) | [`community-love-forall/productive-bees-genesis`](https://github.com/community-love-forall/productive-bees-genesis) | [PR #18](https://github.com/Ayoshiko/productive-bees-genesis/pull/18) | 修复 `MyriadSelectionCache` 并发发布撕裂与 `RandomHoneycombSelector` 单模板缺失导致全部产出丢失（附 4 线程并发压测） | JDK 21 `build verifyReleaseArtifact test` |
| 5 | [`CheesePaste/EcoFlux`](https://github.com/CheesePaste/EcoFlux) | [`community-love-forall/EcoFlux`](https://github.com/community-love-forall/EcoFlux) | [PR #7](https://github.com/CheesePaste/EcoFlux/pull/7) | 修复 `ApplyBiomeDecorationMixin` 负索引替换 Bug、`BiomeTransitionService` 取消前误弹历史/缺群系崩溃/全维度广播包 | JDK 21 `gradlew build` |
| 6 | [`EVGA2048/Create-Distant-Stock`](https://github.com/EVGA2048/Create-Distant-Stock) | [`community-love-forall/Create-Distant-Stock`](https://github.com/community-love-forall/Create-Distant-Stock) | [PR #7](https://github.com/EVGA2048/Create-Distant-Stock/pull/7) | 补齐 `StockCache` 9 个静态缓存停服清理并修复远程 `itemId` 解析 `ResourceLocationException` | JDK 21 全套 12 项 verify + GameTests 编译 |
| 7 | [`Vladeezyy/reterraforged`](https://github.com/Vladeezyy/reterraforged) | [`community-love-forall/reterraforged`](https://github.com/community-love-forall/reterraforged) | [PR #48](https://github.com/Vladeezyy/reterraforged/pull/48) | 修复 Issue #47：提升 `MixinFlowingFluid` 优先级并保留原版坡度流、覆写外部模组错误河流回退流向 | JDK 21 `:common/:neoforge/:fabric:build` |
| 8 | [`baokaixina/emergency-shelter`](https://github.com/baokaixina/emergency-shelter) | [`community-love-forall/emergency-shelter`](https://github.com/community-love-forall/emergency-shelter) | [PR #2](https://github.com/baokaixina/emergency-shelter/pull/2) | 修复 `ChunkSalvage.doPreprocess()` 仅删 `states` 漏删 `blockEntities`/`faults` 导致重装模组时向空气/新方块误注入幽灵方块实体 NBT | JDK 21 `gradlew build` |
| 9 | [`Quzzar/kithkyn`](https://github.com/Quzzar/kithkyn) | [`community-love-forall/kithkyn`](https://github.com/community-love-forall/kithkyn) | [PR #196](https://github.com/Quzzar/kithkyn/pull/196) | 为 `VillageGeneration.searches` 引入带活跃/进行中保护的 LRU 淘汰上限，防止长途探索无限增长（附 2 条 JUnit 5 单测） | JDK 21 `gradlew test` |
| 10 | [`Leviaria/Millenaire`](https://github.com/Leviaria/Millenaire) | [`community-love-forall/Millenaire`](https://github.com/community-love-forall/Millenaire) | [PR #3](https://github.com/Leviaria/Millenaire/pull/3) | 修复 Issue #1：`VillageIntegrityChecker` 改用 `isPositionEntityTicking && areEntitiesLoaded` 消除边界区块重复刷村民爆炸 | JDK 21 `gradlew build` |
| 11 | [`spectrum527/Machinera`](https://github.com/spectrum527/Machinera) | [`community-love-forall/Machinera`](https://github.com/community-love-forall/Machinera) | [PR #107](https://github.com/spectrum527/Machinera/pull/107) | 在 `EnergyNetwork.rebuild()` 缓存路径导体元数据并清理已移除机器，将稳态每 EU 包热路径降至 O(1) | JDK 21 `spotlessCheck` + `EnergyGraphContractTest` + `:neoforge:1.21.1:jar` |
| 12 | [`Raptor324/HBM-Modernized`](https://github.com/Raptor324/HBM-Modernized) | [`community-love-forall/HBM-Modernized`](https://github.com/community-love-forall/HBM-Modernized) | [PR #288](https://github.com/Raptor324/HBM-Modernized/pull/288) | 修复 Issue #284：将 `LevelChunkSilentRemovalMixin` 的 `@Redirect` 改为 MixinExtras `@WrapOperation`，解决与 Moving Elevators 启动冲突 | JDK 21 `:1.21.1-neoforge` & `:1.20.1-forge` + refmap 核验 |

### Batch 6–7（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`fyodor-starovoytov/NeoForge-1.21.1-CopperOverthrow`](https://github.com/fyodor-starovoytov/NeoForge-1.21.1-CopperOverthrow) | [`community-love-forall/NeoForge-1.21.1-CopperOverthrow`](https://github.com/community-love-forall/NeoForge-1.21.1-CopperOverthrow) | [PR #8](https://github.com/fyodor-starovoytov/NeoForge-1.21.1-CopperOverthrow/pull/8) | 修复专用服务端 `NoClassDefFoundError` 崩溃、`onHeadHit` 覆写减伤与循环分配及 `PlayerDropMixin` 越界校验 | JDK 21 `gradlew build` |
| 2 | [`AstralyaStudios/Hexalia`](https://github.com/AstralyaStudios/Hexalia) | [`community-love-forall/Hexalia`](https://github.com/community-love-forall/Hexalia) | [PR #76](https://github.com/AstralyaStudios/Hexalia/pull/76) | 修复捕梦网燃料耗尽客户端粒子失步、香炉容器最大堆叠越界/吞物及未点燃每 tick 分配浪费 | JDK 21 `:common/:fabric/:neoforge` + `spotlessCheck` |
| 3 | [`GregTech6CE/GregTech6`](https://github.com/GregTech6CE/GregTech6) | [`community-love-forall/GregTech6`](https://github.com/community-love-forall/GregTech6) | [PR #512](https://github.com/GregTech6CE/GregTech6/pull/512) | 修复 Issue #487：EMI 线缆合并配方重复选项去重（附新增 6 条 JUnit 5 单测） | JDK 21 `:1.21.1-neoforge:test` + `spotlessCheck` |
| 4 | [`TeamGalena/oreganized`](https://github.com/TeamGalena/oreganized) | [`community-love-forall/oreganized`](https://github.com/community-love-forall/oreganized) | [PR #239](https://github.com/TeamGalena/oreganized/pull/239) | 修复 Issue #235：银护腿潜行时腰部模型未跟随 `body` 姿态 | JDK 21 `:core:jar :electrum:jar` |
| 5 | [`TeamGalena/oreganized`](https://github.com/TeamGalena/oreganized) | [`community-love-forall/oreganized`](https://github.com/community-love-forall/oreganized) | [PR #240](https://github.com/TeamGalena/oreganized/pull/240) | 修复 Issue #237：琥珀金胸甲非纤细皮肤手臂 X 轴偏移 1px | JDK 21 `:core:jar :electrum:jar` |
| 6 | [`IzakyL/folkways`](https://github.com/IzakyL/folkways) | [`community-love-forall/folkways`](https://github.com/community-love-forall/folkways) | [PR #101](https://github.com/IzakyL/folkways/pull/101) | 修复 `CardSync.watch()` 对不可变 `Map.of()` 调用 `.remove()` 导致服务端 C2S 拆包抛 `UnsupportedOperationException`（附 `CardSyncTest`） | JDK 21 `:core:check` + `:lintScaffold` + 架构检查 |
| 7 | [`MightyPirates/TIS-3D`](https://github.com/MightyPirates/TIS-3D) | [`community-love-forall/TIS-3D`](https://github.com/community-love-forall/TIS-3D) | [PR #215](https://github.com/MightyPirates/TIS-3D/pull/215) | 补齐 `InfraredPacketTickHandler` 与 `Network` 的 `SERVER_STOPPED` 清理，消除重载世界 `ServerLevel` 泄露与陈旧 tick | JDK 21 全平台 `build` + `pmdMain` + `spotlessCheck` |
| 8 | [`Mrbysco/ForceCraft`](https://github.com/Mrbysco/ForceCraft) | [`community-love-forall/ForceCraft`](https://github.com/community-love-forall/ForceCraft) | [PR #145](https://github.com/Mrbysco/ForceCraft/pull/145) | 移除 3 个方块实体破坏 `NeoForgeData` 且存在 NPE 风险的 `getPersistentData()` 覆写，并修复 `TimeTorchBlockEntity` 陈旧 `BlockState` 与循环内重复查 ticker | JDK 21 `gradlew build` |
| 9 | [`aszqb1125763/zifeng_s_custom_skill_tree-`](https://github.com/aszqb1125763/zifeng_s_custom_skill_tree-) | [`community-love-forall/zifeng_s_custom_skill_tree-`](https://github.com/community-love-forall/zifeng_s_custom_skill_tree-) | [PR #9](https://github.com/aszqb1125763/zifeng_s_custom_skill_tree-/pull/9) | 修复 Issue #6：防止 AE2 频道技能降级外部模组/管理员设置的更高频道模式，并消除多人每秒争抢导致 `AEConfig.save()` 刷盘抖动 | JDK 21 `gradlew build` |

### Batch 4–5（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`SenDeliver/create-octo-arms`](https://github.com/SenDeliver/create-octo-arms) | [`community-love-forall/create-octo-arms`](https://github.com/community-love-forall/create-octo-arms) | [PR #49](https://github.com/SenDeliver/create-octo-arms/pull/49) | 修复 Issue #47：搬运子世界方块破坏时 `BoundingBox3i.EMPTY` 构造 42.9 亿格异常 AABB 与 `NaN` 物理毒化卡死 + 质心漂移尖峰（附 JUnit 5 测试） | JDK 21 `gradlew build` |
| 2 | [`xxdd001/DimensionalRipper`](https://github.com/xxdd001/DimensionalRipper) | [`community-love-forall/DimensionalRipper`](https://github.com/community-love-forall/DimensionalRipper) | [PR #2](https://github.com/xxdd001/DimensionalRipper/pull/2) | 消除 `EntityTickParallel.LOCK_STACK` 每锁 `ArrayDeque` GC 抖动（改无分配位栈）；修复 `ChunkPrefetcher` 跨维度状态错乱与每秒 `INFO` 日志刷屏 | JDK 21 `assemble test` + 位栈等价测试 |
| 3 | [`CalmDownNova/cosmic-breach`](https://github.com/CalmDownNova/cosmic-breach) | [`community-love-forall/cosmic-breach`](https://github.com/community-love-forall/cosmic-breach) | [PR #1](https://github.com/CalmDownNova/cosmic-breach/pull/1) | 短路 `VoidSafeDrops.voidBound()`，消除非 Aetheria 维度每次击杀触发的 64 格地面扫描 | JDK 21 `gradlew build`（1,451 条单测全通过） |
| 4 | [`x3rdev/MekanismTurrets`](https://github.com/x3rdev/MekanismTurrets) | [`community-love-forall/MekanismTurrets`](https://github.com/community-love-forall/MekanismTurrets) | [PR #37](https://github.com/x3rdev/MekanismTurrets/pull/37) | 修复 Issue #31：激光实体飞入未加载/边界区块后无限堆积导致服务端掉帧与断连，并覆写 `shouldBeSaved() = false` | JDK 21 `assemble test` |
| 5 | [`ianm1647/expandeddelight`](https://github.com/ianm1647/expandeddelight) | [`community-love-forall/expandeddelight`](https://github.com/community-love-forall/expandeddelight) | [PR #123](https://github.com/ianm1647/expandeddelight/pull/123) | 修复 Issue #122：NeoForge 1.21.1 奶类标签从 `c:foods/milk` 统一改为 `c:drinks/milk`（源码 + 生成配方与标签同步） | JDK 21 `clean build` + JAR 核验 |
| 6 | [`miki8461/RenderPulse`](https://github.com/miki8461/RenderPulse) | [`community-love-forall/RenderPulse`](https://github.com/community-love-forall/RenderPulse) | [PR #7](https://github.com/miki8461/RenderPulse/pull/7) | 将 `shared/mc1211` 每帧每个 BER 最多 5 次冗余 `isNonMainWorldBlockEntity` 查询压缩为 1 次并复用 `AABB` | JDK 21 `clean build` |
| 7 | [`Vendetta1871/Better-Than-Village`](https://github.com/Vendetta1871/Better-Than-Village) | [`community-love-forall/Better-Than-Village`](https://github.com/community-love-forall/Better-Than-Village) | [PR #1](https://github.com/Vendetta1871/Better-Than-Village/pull/1) | 优化 `BellScanner.onChunkLoad` 区块加载热路径：用 `chunk.getBlockEntitiesPos()` 替代 24 段 + 4096 格暴力扫描，兼容新生成与读盘区块 | JDK 21 `gradle build` + 实机 `runServer` 冒烟验证 |

### Batch 3（2026-12-10，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`Berry-Club/Excessive-Utilities`](https://github.com/Berry-Club/Excessive-Utilities) | [`community-love-forall/Excessive-Utilities`](https://github.com/community-love-forall/Excessive-Utilities) | [PR #107](https://github.com/Berry-Club/Excessive-Utilities/pull/107) | 修复传输管道扳手切换阻断未同步相邻管道、`TransferNodePing` 穿透阻断端与未加载区块强行加载 | JDK 21 `compileKotlin classes` |
| 2 | [`Berry-Club/Excessive-Utilities`](https://github.com/Berry-Club/Excessive-Utilities) | [`community-love-forall/Excessive-Utilities`](https://github.com/community-love-forall/Excessive-Utilities) | [PR #108](https://github.com/Berry-Club/Excessive-Utilities/pull/108) | 大幅优化量子采石场性能：区块票据半径 `2 -> 0`、消除主线程同步区块生成卡顿、直连 `LevelChunk` 跳过空气段、缓存附魔工具与执行器 `BlockCapabilityCache` | JDK 21 `compileKotlin compileJava` |
| 3 | [`Berry-Club/Excessive-Utilities`](https://github.com/Berry-Club/Excessive-Utilities) | [`community-love-forall/Excessive-Utilities`](https://github.com/community-love-forall/Excessive-Utilities) | [PR #109](https://github.com/Berry-Club/Excessive-Utilities/pull/109) | 修复尖刺伤害不稳定：新增内缩 0.5 像素专用碰撞箱、移除与原版无敌帧冲突的 `% 10` 节流、修复非致死伤害钳制并缓存 FakePlayer Profile | JDK 21 `compileKotlin compileJava` |
| 4 | [`Berry-Club/Excessive-Utilities`](https://github.com/Berry-Club/Excessive-Utilities) | [`community-love-forall/Excessive-Utilities`](https://github.com/community-love-forall/Excessive-Utilities) | [PR #110](https://github.com/Berry-Club/Excessive-Utilities/pull/110) | 修复物品/流体/能量传输节点刷物品与刷流体 Bug、过滤器逻辑反转与嵌套流体过滤器 `StackOverflowError`、空闲粒子包风暴与未加载区块保护 | JDK 21 `compileKotlin classes` |
| 5 | [`HellFirePvP/AstralSorcery`](https://github.com/HellFirePvP/AstralSorcery) | [`community-love-forall/AstralSorcery`](https://github.com/community-love-forall/AstralSorcery) | [PR #2096](https://github.com/HellFirePvP/AstralSorcery/pull/2096) | 修复 Issue #2087：`IsStableArtifactIngredient#getItems()` 与 `ArtifactItem#defaultStack()` 在服务端配置加载前读取 `SERVER` config 导致抛 `IllegalStateException` | JDK 21 `gradle build` |
| 6 | [`henkelmax/easy-villagers`](https://github.com/henkelmax/easy-villagers) | [`community-love-forall/easy-villagers`](https://github.com/community-love-forall/easy-villagers) | [PR #336](https://github.com/henkelmax/easy-villagers/pull/336) | 修复 `BreederTileentity#removeBreedingItems()` 循环中同时递增 `i` 与 `shrink(1)` 导致食物仅消耗一半的 Bug | JDK 21 `gradle check build` |

### Batch 2（2026-12-09，全部 Fork 归档于 `community-love-forall`）

| # | 社区项目（Upstream） | 组织 Fork | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|---|
| 1 | [`Manny-Minecraft/CreateMobGrinding`](https://github.com/Manny-Minecraft/CreateMobGrinding) | [`community-love-forall/CreateMobGrinding`](https://github.com/community-love-forall/CreateMobGrinding) | [PR #20](https://github.com/Manny-Minecraft/CreateMobGrinding/pull/20) | 消除刷怪塔每击杀整包 NBT 同步风暴、修复经验块 `ItemStack` 超 64 越界与 `xpBuffer` 漏标脏、`try/finally` 清理 FakePlayer 武器 | JDK 21 `clean assemble` |
| 2 | [`iamkaf/liteminer`](https://github.com/iamkaf/liteminer) | [`community-love-forall/liteminer`](https://github.com/community-love-forall/liteminer) | [PR #113](https://github.com/iamkaf/liteminer/pull/113) | 修复只读路径 `computeIfAbsent` 导致的 `FakePlayer` 状态泄露与 5 处未判型 `(ServerPlayer)` 强转 | JDK 21 `:common:1.21.1:test :neoforge:1.21.1:build` |
| 3 | [`ausmez/create-storage-neo-forge`](https://github.com/ausmez/create-storage-neo-forge) | [`community-love-forall/create-storage-neo-forge`](https://github.com/community-love-forall/create-storage-neo-forge) | [PR #95](https://github.com/ausmez/create-storage-neo-forge/pull/95) | 修复 Issue #94：快捷键关闭背包喷气背包时水平移动向量卡死 | JDK 21 `compileJava test jar` |
| 4 | [`Emberstar1201/endbound-ember`](https://github.com/Emberstar1201/endbound-ember) | [`community-love-forall/endbound-ember`](https://github.com/community-love-forall/endbound-ember) | [PR #2](https://github.com/Emberstar1201/endbound-ember/pull/2) | 修复 `MovingLight` 的 `ServerLevel` 泄露与未加载区块强行加载，以及 `AutoRepairEnchantment` 玩家 Map 泄露与空闲 tick 分配 | JDK 21 `gradlew build` |
| 5 | [`Atmerek/bits-n-tracks-ce`](https://github.com/Atmerek/bits-n-tracks-ce) | [`community-love-forall/bits-n-tracks-ce`](https://github.com/community-love-forall/bits-n-tracks-ce) | [PR #17](https://github.com/Atmerek/bits-n-tracks-ce/pull/17) | 优化 `BntTransmission` 每 tick 提前分配 `LinkedHashSet`、未制动齿轮无分配快速路径与 `axleFaces()` 常量缓存 | JDK 21 `gradle build` |

### Batch 1（2026-12-09）

| # | 社区项目（Upstream） | 提交 PR | 解决的问题 / 性能改进 | 本地验证 |
|---|---|---|---|---|
| 1 | [`STLN-S1NcLair/Magitech-Neoforge-1.21.1`](https://github.com/STLN-S1NcLair/Magitech-Neoforge-1.21.1) | [PR #32](https://github.com/STLN-S1NcLair/Magitech-Neoforge-1.21.1/pull/32) | 修复 Issue #29：手持 Glistening Lexicon 无法打开 Threadbound 界面（改判 `IThreadBoundItem` + 副手支持） | JDK 21 `compileJava` |
| 2 | [`STLN-S1NcLair/Magitech-Neoforge-1.21.1`](https://github.com/STLN-S1NcLair/Magitech-Neoforge-1.21.1) | [PR #33](https://github.com/STLN-S1NcLair/Magitech-Neoforge-1.21.1/pull/33) | 修复 Issue #30：法杖蓄力中途取消时仍误扣耐久 | JDK 21 `compileJava` |
| 3 | [`Bandit-bytes/reskillable_Reimagined`](https://github.com/Bandit-bytes/reskillable_Reimagined) | [PR #80](https://github.com/Bandit-bytes/reskillable_Reimagined/pull/80) | 修复方块技能校验绕过、图腾创造模式/假人校验缺失，并优化 `onCropGrow` 热路径分配 | JDK 21 `gradle build` |
| 4 | [`marc-perez-dev/DirectAuth`](https://github.com/marc-perez-dev/DirectAuth) | [PR #4](https://github.com/marc-perez-dev/DirectAuth/pull/4) | `EntityTickEvent.Post` 改为 `PlayerTickEvent.Post` 避免全实体遍历，并消除冗余 Map 查询 | JDK 21 `gradle build testmodClasses` |
| 5 | [`Wehavecookies56/Kingdom-Keys`](https://github.com/Wehavecookies56/Kingdom-Keys) | [PR #137](https://github.com/Wehavecookies56/Kingdom-Keys/pull/137) | 修复 Issue #136：Commands 菜单及 4 组同类装备校验失败导致的空指针崩溃（客户端 + 服务端） | JDK 21 `compileJava test` |
| 6 | [`RuoChennn/MapSyncer-for-XaeroWorldmap`](https://github.com/RuoChennn/MapSyncer-for-XaeroWorldmap) | [PR #38](https://github.com/RuoChennn/MapSyncer-for-XaeroWorldmap/pull/38) | 修复 Issue #33：同步超 1000 个区域时的服务端派发与客户端写队列内存溢出（OOM）背压控制 | JDK 21 `build` + 19,351+ 回归断言（含新增 30 条背压测试） |

---

*持续更新中 — 每一批社区开源帮扶项目均归档在 [`community-love-forall`](https://github.com/community-love-forall)。*
