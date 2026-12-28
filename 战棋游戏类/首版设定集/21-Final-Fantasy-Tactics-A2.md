# 最终幻想战略版 A2：封穴的魔法书｜NDS 设定集首版
> **✅ 已升级为全量归档（2026-12-28，阶段 C4）**——本页内容已拆分迁移至 [最终幻想战略版A2 全量档案](../最终幻想战略版A2/游戏概览.md)（概览+机制分析 12 篇+数值数据 11 篇+特色文档 4 篇，含 [裁判法则学](../最终幻想战略版A2/特色文档/裁判法则学.md) 独有专题），本页保留为研究底稿与升级前基线快照。


[战棋首版目录](./README.md) · [品类总览](../_index.md) · [采集策略](../../采集策略/战棋游戏类采集策略.md)

> 范围：Square Enix 的 Nintendo DS《ファイナルファンタジータクティクス A2 封穴のグリモア》（Final Fantasy Tactics A2: Grimoire of the Rift）。GBA《战略版 Advance》只作为前作对照，PS《最终幻想战略版》的技能、读条和资料不套入此表。已核对原版手册与公开数据；纸面案例未实机。

## 1. 伊瓦利斯、小队与任务结构

| 要素 | 原作的角色 | 对资料结构的意义 |
| --- | --- | --- |
| 卢索（Luso） | 经魔法书进入异世界伊瓦利斯，加入希德（Cid）的公会，在任务与旅程中寻找归路 | 不把跨作品出现的伊瓦利斯角色全部归作同一战役或同一职业版本 |
| 公会与各族同伴 | 队员的种族过滤可选职业；不同职业的行动、反应与辅助能力可组织不同队形 | 「种族 × 当前职业 × 装备 × 已掌握能力」是不同字段，不只写一个等级 |
| 地区和公会事务 | 地图区域串联任务、酒馆、商店、拍卖；任务包括主线、支线和可派遣活动 | 厂商宣传超过 300 个任务，不等于超过 300 张独立的战斗地图，也不把派遣当打赢一关 |
| 裁判与公会特权 | 在许多战斗中，裁判先展示当地的战斗法则，并由玩家选公会特权。守法奖励与主任务奖励分列 | 法则既是当图的约束，也是战前选人、法术和复活计划的依据 |

[任天堂日版介绍](https://www.nintendo.co.jp/ds/software/a6fj/index.html) · [Square Enix 北美发行稿](https://www.nintendoworldreport.com/pr/15585/final-fantasy-tactics-a2-comes-to-america-june-24) · [DS 原版手册扫描](https://romtail.net/wp-content/uploads/2025/06/nintendo-ds-manual-Final-Fantasy-Tactics-A2-Grimoire-of-the-Rift.pdf)。

## 2. 法则不是每场随机掷一次

老采集策略写「每场随机禁规条」。DS 手册的典型次序是显示目标和这场适用的法则，再部署单位与选择公会特权。已有剧本任务记录可以将任务名和可预知限制对应起来；同期游玩报告还观察到重开同一战时法则不变。此处先限于有脚本的战斗，不用一个固定任务否定其他遭遇类型可能有不同排法，也不把每次重开当作重掷到宽松法则。

| 状态 | DS 手册与台词的常规后果 | 版本或场景边界 |
| --- | --- | --- |
| 守法 | 可保留本场所选公会特权，胜利时另获法则奖励，并仍可按条件复活倒下队友 | 法则奖励与本来就有的 EXP 等结算分开，复活也要有合适能力、资源与可用目标 |
| 违例 | 本场失去特权与法则奖励，倒下的队友不能在战斗中复活；手册将相关 KO 显示区叫 Jail | 不是 GBA《Advance》红牌后把违规者送入监狱的同一流程。记录违规动作、谁倒下、何时显示 Jail |
| 公会试炼等特例 | 守法有时本来就是试炼目标 | 不能套「只要能赢就可以选择失去额外奖励」；先查任务目标、裁判及是否存在该特权 |

[DS 手册 pp.38–42](https://romtail.net/wp-content/uploads/2025/06/nintendo-ds-manual-Final-Fantasy-Tactics-A2-Grimoire-of-the-Rift.pdf) · [原作希德讲解转录](https://gamefaqs.gamespot.com/ds/937330-final-fantasy-tactics-a2-grimoire-of-the-rift/faqs/55181) · [同期游玩观察](https://archive.rpgamer.com/games/ff/ffta2/reviews/ffta2strev1.html) · [GBA《Advance》手册](https://www.nintendo.com/eu/media/downloads/games_8/emanuals/game_boy_advance_8/Manual_GameBoyAdvance_FinalFantasyTacticsAdvance_EN_DE_FR_ES_IT.pdf)。

### 道具禁令：一瓶药和之后的救命权限

选择有记录的 **Wanted: Magick Weapon**。任务资料列禁止使用 Items。固定公会特权与白魔道士技能，白魔道士已掌握 Raise 或持可临时赋予该能力的 Staff of Blessings。让测试队伍遭遇相同的中途 KO，白魔道士保有至少 10 MP，目标合法且在可用距离。

| 路线 | 中途选择 | 需要观察的结果（方案，未实机） |
| --- | --- | --- |
| A 守法 | 不执行道具命令；中途用法术或站位应对，再试 Raise | 应仍可选择合格 KO 目标。记录特权图标、复活后 HP 和最后的法则额外奖励 |
| B 违规 | 在较早一回合使用 Potion，随后重复同样复活尝试 | 对照裁判、特权指示、Jail 与 Raise 选单是否仍能选目标；没有法则奖励不等于没得到任何过关奖励 |
| 额外控制 | 不把违规放在终结敌人的最后动作，也不开没有裁判的地图 | 避免同时测试结算顺序和常规规则；两支保留相同法术能力、距离、MP 和 KO 人员 |

[任务限制记录](https://www.thonky.com/ffta2/quest/wanted-magick-weapon) · [BradyGames 授权指南白魔法表](https://ptgmedia.pearsoncmg.com/images/9780744010299/samplepages/10299%20ffta2.pdf)。使用道具能保住眼前一人，却可能让稍后无法挽回另一个倒下单位；这和把禁令设计成不可点击的菜单不同。具体命中、回复比例和触发时点仍应看实机。

## 3. 回合、MP 与朝向

和按整军交替的[《高级战争》](./19-Advance-Wars-1-2-Re-Boot-Camp.md)不同，DS 手册按个体速度排列轮次。速度较高、上一轮少行动或只等待通常可更早再行动。可先移动再行动，也可反过来；结束时选朝向。手册认为背后攻击伤害较高，正面较低。不要把行动节省直接抄成[《三角战略》](./07-Triangle-Strategy.md)的一定百分比：速度、待机、行动耗时和预测顺序应另记。

| 白魔法 | 授权指南的消耗 | 在同一队伍的用途 |
| --- | ---: | --- |
| Cure | 8 MP | 当前就需要低成本回复 |
| Cura | 14 MP | 高于一次基础回魔预算时，可能要多等一轮 |
| Raise | 10 MP | 唯有合法 KO 目标和裁判条件允许时，MP 预算才有用 |

原版手册给出开战 0 MP、随战斗获得 MP；同期观察以普通个体行动 +10 为例。假设某白魔道士首次获得 10，若先用 Cure 剩 2，下一次 +10 也只有 12，暂不足 14；不使用则到 20。这个算例要固定具体法术已装、没有回魔特权、没有队友供给或其他道具，并记录 MP 在哪个行动窗口刷新。对眼前伤势的立即处理可能比省法力重要；问题是下一次行动有没有足够资源，不是单比每点治疗量。[DS 手册 pp.44–49](https://romtail.net/wp-content/uploads/2025/06/nintendo-ds-manual-Final-Fantasy-Tactics-A2-Grimoire-of-the-Rift.pdf) · [同期 MP 观察](https://rpgland.com/games/fft/a2/review.html) · [法术表](https://ptgmedia.pearsoncmg.com/images/9780744010299/samplepages/10299%20ffta2.pdf)。

## 4. 任务、拍卖与职业组成的经济闭环

| 资源或状态 | 进入系统的方式／用途 | 研究时不要混用 |
| --- | --- | --- |
| EXP／AP | EXP 提升角色等级；能力可通过持有适用装备临时使用，以 AP 掌握进而离开原装备 | 每战的角色升级不等于已掌握装备能力；记录当前职业的能力栏、可选次级能力组及其权限 |
| CP | 公会可用来参加相关试炼、地区拍卖等 | 不和零钱或普通物品币价相加；拍卖竞标筹码与进入拍卖前的 CP 也分开 |
| 金币（gil） | 支付部分任务费、在商店买东西 | 配方达成不等于买到了成品。把装备是否在售、购买支出和剩余库存分列 |
| 战利品（loot） | 按所需类别和等级交到集市／配方系统，解锁装备销售；某些商品买完要重新提交配方 | 掉落素材不是直接发成品，也不是通用 AP；同一次提交和同一个商店货架要留截图 |
| 人员与时机 | 对可派遣任务分派单位；等待其处理期间，不能当空闲队员随意调用 | 不把派遣的完成当成手操战斗记录，考察战队深度时记该角色何时不可用和归队 |

**一条有交叉的种族职业链。** 授权指南把人族 Hume、Nu Mou 与 Moogle 列在黑魔道士可用群中；Hume 要先掌握一项白魔道士行动能力，后两族起初可用。作为目标之一，黑魔法 Fire 由 Rod 提供，法术成本 8 MP，资料表给掌握门槛 100 AP。可检验「先临时装备试用 → AP 到门槛 → 换装后仍可调用」，再试转职后作为可选能力组。不要假设所有种族都可用同一双职业，也不要把任务里得到了素材就算已学会法术。[DS 手册 pp.24–36](https://romtail.net/wp-content/uploads/2025/06/nintendo-ds-manual-Final-Fantasy-Tactics-A2-Grimoire-of-the-Rift.pdf) · [授权职业指南](https://ptgmedia.pearsoncmg.com/images/9780744010299/samplepages/10299%20ffta2.pdf) · [Fire AP 资料表](https://finalfantasy.fandom.com/wiki/Black_Magick_%28Tactics_A2%29)。与[《回声》](./18-Fire-Emblem-Echoes-Shadows-of-Valentia.md)的战技做对比：A2 的部分能力掌握后可脱离教学装备，而《回声》仍可能要带关联武器才能用特定战技。

### 「地图放置」拆成三种机制

1. **GBA《Advance》搭世界图：** 手册写地点符号可放到世界地图空位，并有位置组合作用。这是旧目录「地图放置」的实际前作脉络。
2. **DS A2 走既定地区图、竞拍地盘：** 世界和区域里的目的地是预设入口，玩家通过周期性拍卖争地区优胜与权益；拍卖不是在大陆新放地形。
3. **DS A2 在战棋上摆人：** 开战在可用起始格放队员及定朝向；地图坐标是出击配置而不是改写世界地图。记录初始位置限制和面向，不混成跨战役地理变化。

[GBA 世界地图原手册](https://www.nintendo.com/eu/media/downloads/games_8/emanuals/game_boy_advance_8/Manual_GameBoyAdvance_FinalFantasyTacticsAdvance_EN_DE_FR_ES_IT.pdf) · [DS 地图、拍卖、部署手册 pp.16–17、36–40](https://romtail.net/wp-content/uploads/2025/06/nintendo-ds-manual-Final-Fantasy-Tactics-A2-Grimoire-of-the-Rift.pdf)。

## 5. 发行与实机待补

日本 DS 于 **2007-10-25** 发售，Square Enix 北美稿列 **2008-06-24**，PAL 稿列 **2008-06-27**。用实际地区、语言、存档类型、关卡入口和难度标注记游戏；不拿发行年份替代北美或欧版的文本标注。[日本 DS](https://www.nintendo.co.jp/ds/software/a6fj/index.html) · [北美发行稿](https://www.nintendoworldreport.com/pr/15585/final-fantasy-tactics-a2-comes-to-america-june-24) · [PAL 发行稿](https://www.nintendoworldreport.com/news/16240/final-fantasy-tactics-a2-grimoire-the-rift-available-now-in-europe)。

| ID | 最小对照（未实机） | 证据 |
| --- | --- | --- |
| A2-01 | 同任务重开两次；换一个有剧本任务，再加一场普通遭遇 | 目标、法则、裁判和可选特权，分清固定与遭遇类型 |
| A2-02 | Wanted: Magick Weapon 早期用／不用 Potion，随后同一 KO 尝试 Raise | 选单目标、法则状态、特权、复活及结算，不在终结时改变法则 |
| A2-03 | 固定白魔道士技能，首轮 Cure 或不花 MP | 0 MP 起点、每次个体轮的回补、Cura 何时可用、待机次序 |
| A2-04 | 分别在未掌握／掌握 Fire 时换下 Rod；Hume 前提和另外两族分测 | 装备、AP、技能栏与职业可选状态，并记素材和购买不算 AP |
| A2-05 | 区域竞拍前后与战场起始部署分别记录 | 地图坐标、区域权益、CP 和筹码变化；用两个记录证明不是同一个旋钮 |
