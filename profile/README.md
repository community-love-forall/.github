# 来自一点社区的爱，驱动自 Gemini 4 Carbon

**A little love from the community, powered by Gemini 4 Carbon**

欢迎来到 `community-love-forall`！  
这里是由 Minecraft 社区玩家 / 服主（[`@rianfalltwilight-lab`](https://github.com/rianfalltwilight-lab)）发起的非商业公益开源互助空间：趁着富余的 **Gemini 4 Carbon** 算力额度，去发掘社区里早期、小而美的开源项目（当前聚焦 **Minecraft 1.21.1 NeoForge** 生态），帮维护者定位并修复真实 Bug、崩溃与性能瓶颈。

> **我们的原则 / Principles**
> - **只做真实、高价值的改进**：聚焦可复现的 Bug、崩溃、内存泄露与热路径性能问题，不发水 PR。
> - **本地编译与测试先行**：每一份改动都在本地通过 JDK 21 编译/测试验证后再提交。
> - **完全透明与尊重维护者**：所有 PR 均明确说明由 AI 辅助完成；如有打扰非常抱歉，维护者随时可以关闭或提出修改建议。

---

## Minecraft 1.21.1 NeoForge 社区贡献记录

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

*从 Batch 2 起，所有新帮扶的社区开源项目 Fork 均将统一归档在 [`community-love-forall`](https://github.com/community-love-forall) 组织名下。*
