# 群岛远征更新日志 · Kingdom Expedition Changelog

## R79 · 远征风格卡 / Expedition campaign card

- 新版风格卡描绘向腐化群岛进发的帆船。中文署名为「2046的纽约」，英文署名为「KyleSince2046」。已有存档和玩法保持不变。
- The new campaign card shows a ship sailing toward the Corrupted Isles. The credit reads “KyleSince2046” in English and “2046的纽约” in Chinese. Saves and gameplay are unchanged.

## R78 · 航线与资源 / Routes and resources

- 新开远征按实际可用的资源分配十座岛。每座岛至少有两类资源，越往后资源数量持平或增加。无 DLC 也能玩，老档沿用原来的地图。
- 每条五岛航线都不会重复投放同一项资源。分岔两边各有独占资源，错过的要留到腐化群岛再补。
- 最迟第二岛能遇到坐骑，连续两座岛不会都没有坐骑。神器与武器可用时，前两岛也会各出现至少一种。钻石仍需自己规划。
- 升级菜单上下切换升级项，左右切换底部按钮。

- New expeditions build ten islands from the content available in your game, including base-game-only setups. Each island offers at least two categories. Resource counts stay level or grow as you sail. Existing campaigns keep their maps.
- Each five-island route has no repeat resources. Each side of a fork has exclusive finds. Return for the ones you skipped in The Corrupted Isles.
- Find a mount by island two, with no two consecutive islands lacking a mount. When relics and weapons are available, both appear within the first two islands. Plan your gem spending.
- In the upgrade menu, move up or down through upgrades and left or right between the bottom buttons.

## R76–R77 · 远征难度与腐化群岛 / Expedition tiers and The Corrupted Isles

- 新增远征Ⅰ～Ⅴ。开局前三天不提前出怪进度，第 21 天起全额生效。通关当前档后解锁下一档。
- 从远征Ⅱ开始，普通夜袭和血月采用北欧配置，另有贪婪骑士和弓手参战。拆门反击采用奥林匹斯配置。完整组合需要北欧与奥林匹斯两个 DLC。修复粉碎者提前撤退的问题。
- 远征Ⅲ农田基础产量减半。远征Ⅳ昼短夜长，夜袭敌人延迟两个游戏小时撤退。远征Ⅴ第 15 天迎来首个血月，前八年每八天一次。两侧仍有威胁时同时进攻，次夜照常出兵。
- 解放首章五座岛后，可选择开启第二章「腐化群岛」，探索另外五座岛。岛屿拥有各自的祝福或负面效果，解放可清除负面效果。

- Five new difficulty tiers unlock in order, starting with Expedition I. The wave progression bonus starts on day 4 and reaches full strength on day 21.
- From Expedition II, regular raids and Blood Moons use Norse Lands waves with extra Greed Knights and archers. Portal retaliation uses Call of Olympus waves. Both DLCs are required for the full mix. Fixed Crushers retreating too early.
- Expedition III halves base farm yields. Expedition IV shortens days, lengthens nights and delays the dawn retreat by two in-game hours. Expedition V brings Blood Moons every eight days from day 15 through year eight. Both sides attack when active, with no recovery night.
- Liberate the first five islands to unlock an optional second chapter, The Corrupted Isles, with five more islands. Islands can have blessings and penalties. Liberation removes penalties.

## R75 · 登岛恢复与功能隔离 / Island recovery and independent features

- 出航前保存快照，抵达目标岛后才结算升级。回到走过的岛时，按原版岛位与世界种子重新关联，保留已探索路线、升级、资源和任务记录。
- 修复部分登岛异常会让整场远征停止的问题。单项功能出错时，其他功能继续运行。分支不明确时不会替玩家选择，存档隔离失效仍会请求退出。

- The mod saves a snapshot before sailing and applies upgrades on arrival. Returning to a known island reconnects it using the game’s island and world seed, retaining the route, upgrades, resources and quest history.
- Individual feature errors no longer suspend the entire expedition. The mod will not guess an ambiguous branch. It still requests an exit if it cannot isolate saves.

## R72–R74 · 旧档与本地双人 / Existing saves and local co-op

- 增加出航备份核验、丢冠继位恢复和远征入口重试。修复双人钱袋升级影响另一位玩家的问题。
- Added departure backup checks, succession recovery after crown loss and a retry for the Expedition menu entry. Fixed purse upgrades affecting the other player.

## R71 · 阿尔弗雷德的分身坐骑 / Alfred’s clone mounts

- 修复狮鹫、狼、地狱犬等坐骑召出普通马分身的问题。分身跟随本体的坐骑外观、朝向和动画帧，保留原有受击与退场机制。
- 修复经典战役中按类型查找加米金或二号玩家的雄鹿时可能退回普通马的问题。

- Alfred’s clone now mirrors the current mount’s appearance, direction and animation frames, including griffins, wolves and Cerberus. Its damage handling and lifetime are unchanged.
- Fixed a lookup that could replace Gamigin or the second player's stag with a regular horse in the classic campaign.

## R70 · 启动与存档选择 / Startup and save selection

移除模组对 Steam 进程的检测和等待，避免已打开 Steam 时仍被拦截。请继续从 Steam 库启动。每次启动都需要选择存档，若游戏自动重启，请在新窗口重新选择。远征存档隔离和目录验证保持不变。

Removed the mod’s Steam process check and retry delay to prevent false warnings from blocking startup. Launch from your Steam library as usual. Choose a save profile on each launch, including after an automatic restart. Expedition save isolation and folder verification are unchanged.

## R69 · 弓手、地狱犬充能与君主技能 / Archers, Cerberus charges and ruler abilities

- 补齐弓手与召唤阴兵缺少的弹药对象池，修复地狱犬召出的远程兵有射击动作却发不出弹丸的问题。
- 取得额外充能后，地狱犬每次召唤只消耗一格。阴兵退场不再额外扣除充能或延长冷却。
- 修复战斗鼓舞、蝙蝠变身和分身在冷却结束后仍可能被恢复动画锁住的问题。未点冷却升级或共鸣时同样生效。
- 同种神器重新生成时，新实例可以接续本玩家的冷却。保留洛基法杖的变身与还原规则，武器数值、费用和按键不变。

- Restored missing projectile pools for archers and summoned troops, including regular and flaming shots from Cerberus’s ranged units.
- With the extra charge unlocked, each Cerberus summon spends one charge. Dismissing the troops no longer consumes another charge or restarts the timer.
- Fixed a recovery animation that could leave Zangetsu, Gebel or Alfred unable to cast again after cooldown, even without cooldown upgrades or Resonance.
- Rebuilt relics can resume the correct player’s cooldown. Loki’s transformation rules, weapon stats, costs and controls are unchanged.

## R68 · Steam 启动检测 / Steam startup detection

启动时先在当前 Windows 会话中查找 Steam，未找到时再通过 Windows 会话服务复核。最多检查 5 轮，间隔半秒。仍未检测到时退出，不自动选择存档。若再次弹窗，请提供游戏目录下的 KingdomExpedition/Startup-R68.log 和 BepInEx/LogOutput.log。

The mod checks for Steam in your Windows session and uses Windows Terminal Services as a fallback. It tries up to five times, half a second apart. If detection still fails, the game exits without selecting a save profile. If the warning returns, please share KingdomExpedition/Startup-R68.log and BepInEx/LogOutput.log.

## R67 · 赫尔墨斯钱袋与等级标记 / Hermes purse and level markers

**钱袋外观**　未升级时保留原来的钱袋。奥林匹斯资源可用时，一级换成赫尔墨斯大钱袋，二级和三级在一级基础上分别加宽 20% 和 40%，高度不变。袋底边缘的一、二、三颗金钻代表当前等级。没有相应资源时，继续放大原钱袋。

**货币显示**　切换钱袋后会刷新袋内的金币和宝石，修复余额正确但画面少显示货币的问题。

**Purse appearance**　Level 0 keeps your original purse. With Call of Olympus resources available, level 1 equips the Hermes purse. Levels 2 and 3 make it 20% and 40% wider than level 1 at the same height. One, two or three gold diamonds along the bottom edge show your level. If the Hermes purse is unavailable, your original purse expands instead.

**Currency display**　Switching purses now refreshes the coins and gems inside, fixing a mismatch between the visible contents and your balance.

## R66 · 钱袋扩容 / Purse capacity

**容量**　移除副袋，金币和宝石都放在同一个钱袋里，大小保持不变。三级累计容量加成从 +5 / +10 / +20 调整为 **+10 / +20 / +30**。已有远征保留升级等级，读档后应用新数值。实际溢出仍由游戏的碰撞机制决定。

**Capacity**　The side pouch is gone. Coins and gems keep their original size and share one larger purse. Total bonuses at levels 1–3 increased from +5 / +10 / +20 to **+10 / +20 / +30**. Existing expeditions keep their upgrade levels and receive the new bonuses on load. In-game physics still determines when coins spill.

## R65 · 同岛再次召唤分身 / Summoning clones again on the same island

**分身与解放提示**　修复拥有共鸣时，分身退场、冷却结束后仍可能无法在同一座岛再次召唤的问题。岛屿解放卷轴精简为山体门、解放结果与奖励。

**Clones and liberation notices**　Fixed an issue where Alfred could remain unable to summon another clone on the same island after the previous clone disappeared and the cooldown expired with Resonance equipped. The liberation scroll now shows just the cliff portal, the result and the reward.

## R64 · 分身共鸣与岛屿解放 / Clone Resonance and island liberation

**共鸣**　每次分身出现时判定一次共鸣。触发后，分身退场时恢复召唤并点亮火把提示。未触发时按原有冷却时间恢复。

**解放奖励**　摧毁山体门后，独立卷轴会显示每位君主获得的 1 点升级奖励。即使本岛三项任务已经完成，仍可领取一次。回访不会重复发放。

**Resonance**　Each summon rolls for Resonance once when the clone appears. If it triggers, the ability becomes ready and the torch lights up when the clone disappears. Otherwise, the usual cooldown applies.

**Liberation reward**　A separate scroll now shows the 1 upgrade point each monarch earns for destroying the cliff portal. This reward is available even after completing all three island missions. Revisiting the island does not award it again.

## R63 · 岛屿资源分布 / Island resource distribution

**资源抽取**　新远征按坐骑、隐士、雕像、神器与角色能力、角色武器五类抽取。神器和角色能力共用一类，同类中符合条件的候选机会相同。保留第四岛神器保底、每岛最多一位角色和同一路线资源去重规则。

**五岛分布**　重新调整各岛的资源数量和类别权重。第一至第五岛分别偏向坐骑、武器、雕像、神器与角色能力、隐士。五岛标准资源价值预算依次为 10、12、15、18、20 点，第三岛允许 13 至 16 点。

**Resource selection**　New expeditions draw from five categories. Mounts, hermits, statues and weapons each have their own pool. Relics and monarch abilities share the fifth. Eligible options within a pool have equal odds. The fourth island retains its guaranteed relic, each island allows at most one monarch, and resources cannot repeat along the same route.

**Island distribution**　Resource counts and category weights have changed. Islands I through V favor mounts, weapons, statues, relics or monarch abilities, and hermits respectively. Standard resource budgets are 10, 12, 15, 18 and 20 points. Island III allows 13 to 16 points.

## R62 · 四向航图与全彩图鉴 / Four-way navigation and full-color icons

**导航**　编年史用 Q / E 或左右肩键切换栏目。方向键和十字键在栏目内移动。编年史和出航航图都按画面位置选岛。从一岛连续向右会经过二-A、三-A，在二-A 向下即可到二-B。

**岛屿与资源**　可前往和已到访的岛屿显示用途摘要、全彩图标和资源说明。未揭示的资源只显示类别与数量。图鉴同时展示昼夜马和日月战车的两种形态。「蓝狼」改名为「狼」，旧档同步显示新名称。

**装备**　取消在原祭坛旁用 E、O 或手柄上一栏目键免费卸下神器或武器的操作。保留营地付费切换和人物、神器共用技能位的规则。

**Navigation**　Switch Chronicle tabs with Q / E or the shoulder buttons. The arrows and D-pad now move within a tab. Both charts follow the islands’ positions. Press right twice from I to reach II-A and then III-A. Press down from II-A to reach II-B.

**Islands and resources**　Reachable and visited islands show a short overview, full-color icons and item descriptions. Hidden resources show only categories and counts. The collection displays both forms of the day/night horse and the sun/moon chariot. Blue Wolf is now Wolf in new and existing saves.

**Equipment**　E, O and the previous-tab controller button no longer unequip relics or weapons at their original altars. Paid swaps at camp still work. Relics and monarch abilities continue to share a slot.

## R61 · 黄金剑伤害与地面判定 / Golden Sword damage and ground hits

**黄金剑**　每次命中的伤害从 10 点提高到 22 点。剑尖触地后 0.2 秒内，刚进入原攻击范围的地面目标也会受伤。对空判定仍持续到触地后 0.4 秒。每把剑每次挥击对同一目标只造成一次伤害。

**Golden Sword**　Damage increased from 10 to 22 per hit. Ground targets that enter the original attack area within 0.2 seconds of impact now take damage too. The aerial hit window remains 0.4 seconds. Each sword can hit a given target only once per swing.

## R60 · 黄金剑对空斩击 / Golden Sword aerial strike

**黄金剑**　挥刀光现在紧贴剑刃。剑尖触地后，金色剑气从落点直冲高空。对空判定持续到落地后 0.4 秒，飞行怪的身体边缘进入攻击范围也能命中。每次挥剑对同一目标只造成一次伤害，前方射程仍为 4 格，伤害仍为 10 点。

**Golden Sword**　The golden trail now follows the blade. When the tip hits the ground, a second strike rises straight from the point of impact. The sword can catch flying enemies for 0.4 seconds after landing, even if only the edge of their hitbox is in reach. Each swing hits each target once. Damage stays at 10 and forward reach at 4 units.

## R59 · 海拉阴兵箭矢回收 / Ghost arrow cleanup

**海拉阴兵**　修复阴兵弓手射出的箭命中后长期留在地面的问题。箭落定后会自动回收，普通弓手的箭不受影响。阴兵出场继续使用原版北欧召唤动画。

**Hel’s warriors**　Arrows fired by ghost archers now disappear shortly after they land. Regular archers’ arrows are unaffected. Summoned warriors keep their original Norse Lands entrance animations.

## R58 · 分身武器 / Alfred’s clone weapons

阿尔弗雷德分身期间，按一次武器键，本体和分身会从各自的位置同时使用同一把武器。黄金剑、穿云弩、星象仪和震地巨锤都支持。每次合计消耗 1 枚金币，共用一次冷却。分身消失后恢复单人出招。

While Alfred’s clone is active, one button press makes both riders attack from their own positions with the same weapon. This works with the Golden Sword, Skybreaker Crossbow, Astrolabe and Quake Hammer. The pair spends one coin and shares one cooldown. When the clone disappears, only the original rider attacks.
