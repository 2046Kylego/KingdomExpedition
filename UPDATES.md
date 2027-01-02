# 群岛远征 · Kingdom Expedition

[返回说明书 / Back to guide](README.md) · [中文](#中文) · [English](#english)

## 中文

日期按发布仓库的提交时间整理。

### 2027-01-03

- **R135** 增加战役确认兼容处理，避免部分环境下选中群岛远征后进入经典首岛。仅在确认时识别远征卡片。

### 2027-01-02

- **R134** 修复在死亡之地骑乘狮鹫时坐骑可能隐身的问题。两位君主的狮鹫在该主题下均保留经典外观。
- **R133** 修复洛基法杖（蛇杖）触发神器共鸣后无法解除变身的问题。共鸣改在还原时判定，触发后松开按键即可再次变身。
- **R132** 震地巨锤在身躯内部和前后各 2 格内对敌伤害从 22 点调整为 11 点，鹿仍一击必杀。外围伤害和天马落地伤害不变。
- **R131** 修复混合夜袭撤退和读档后波次识别问题，避免已撤离战斗的混合兵或无威胁的野猪阻碍血月结束。保留原有难度和旧档配置。
- **R130** 修复传送门反击后，敌人已清空但血月或黑暗仍不结束的问题。
- **R129** 修复本体和分身同时用震地巨锤击中同一敌人时将其击飞过远的问题。两锤分别造成伤害，只击飞一次。
- **R128** 下调新战役远征Ⅰ至Ⅴ的出兵量，首岛前 30 天累计出兵目标约为诅咒的 1.2、1.5、1.75、2、2.3 倍。已有战役保留原难度。

### 2027-01-01

- **R127** 修复冲撞怪死亡后仍被当作威胁，导致工人和村民来回逃跑、天亮后仍不复工的问题。旧档可继续，联机双方请更新。
- **R126** 防守夜工人和新招募的村民逃回墙内后，如果原路仍有敌人，会先等待再返回。旧档可继续，联机双方请更新。
- **R125** 修复血月清场后仍停在凌晨的问题。旧存档可直接继续，连续两轮确认没有敌人、反击或传送门出兵后恢复时间。在线双人请双方更新。
- **R124** 升级菜单按单人、本地双人和联机显示键盘及手柄操作。支持左摇杆或十字键选择，下方面键确认，右侧面键撤销。联机双方各用本机 WASD 和 F。
- **R123** 普通夜袭结束后，已脱离波次且原版确认没有威胁的残留敌人不再阻止工人修墙。仍在攻击、石化中或准备反击的敌人继续阻止临时派工。
- **R122** 「日进斗金」每天黎明在每位君主身边各掉落 2/3/4 枚金币，单人收益不变。

### 2026-12-31

- **R121** 银行家暂时缺席时，「经济上行」也能读取本岛城堡的金库存款。
- **R120** 天马飞行落地时触发巨锤地裂和范围伤害，播放黄金剑砸地声。无需装备武器，不额外扣币。在线双人请双方更新。
- **R119** 修复普通夜袭清场后工人仍不修墙的问题。连续 12 秒确认没有威胁后，受损城墙可重新请求维修。出现增援或反击时工人重新避险。在线双人请双方更新。
- **R118** 随身金库的「金库 +1」提示恢复到原来的较低位置，减少分屏时文字被画面上沿裁掉的情况。
- **R117** 解放普通岛后，本岛祝福永久惠及本档所有岛屿，负面词条清除。腐化岛净化后清除两项负面词条。编年史新增「全局祝福」，海图和解放提示显示变化。旧档自动继承已解放岛屿的祝福，联机双方请同步更新。
- **R116** 远征Ⅰ～Ⅴ首登和回岛前四晚均按 20%、40%、65%、85% 限制夜袭强度，原版更弱时保留原值。前两晚血月改为普通夜袭，前四晚限制粉碎者、飞贼和骑士。第五晚恢复正常。拆门反击不变。离岛不足五天回访沿用旧倒计时，读档不刷新。兼容旧战役，联机双方请同步更新。
- **R115** 普通夜袭结束后，如果王国仍在避险，连续 12 秒确认没有威胁后会再次检查安全状态，让工人恢复工作。保留活怪、反击和传送门出兵判定。
- **R114** 修复战斗结束后死亡怪物仍可能让工人避险的问题，修正回岛后受损城墙可能显示为完整墙面的情况，修复钱袋显示金币时偶发的初始化错误。在线双人请双方同步更新。
- **R113** 修复火焰塔投出的火罐落地后可能没有持续燃烧伤害的问题。
- **R112** 支持原版在线双人。双方安装相同版本后，由房主通过 Steam 邀请好友。两人各自操作武器、神器和升级，房主保存远征进度。

### 2026-12-30

- **R111** 游戏和 Unity 版本只记入日志，读取失败也能正常选择存档。通过独立存档检查后才加载远征玩法。加载器可按修订号区分新旧插件，升级时仍请移走旧版。
- **R110** 星象仪的起点法阵半径从 2 扩大到 2.5 身位。闪现命中或进入法阵的敌人和猎物都会减速 85%。离法阵越远，预警声和爆炸声越轻，阵心移出屏幕后静音。
- **R109** 新远征的三项任务提高了本岛累计目标。「撒币女王」需有效消费 300 枚金币，「马不停蹄」需骑行 8888 米，「想致富，先撸树」需砍伐 100 棵树。已开始的远征沿用原目标。
- **R108** 星象仪闪现时会击伤沿途和落点的猎物，命中后存活的猎物会减速 4 秒。起点法阵爆炸时，阵内的鹿会被一击击杀。
- **R107** 修复了本地双人升级时右侧玩家有时无法移动光标或按 K 误加点的问题。2P 用 U/J 上下选升级，H/K 左右选底栏，L 确认。在第一项按 U，再按 L 就能确认出航。
- **R106** 震地巨锤在君主脚下和左右各 2 身位内对敌人造成 22 点伤害，直接击杀鹿。外圈仍对敌人造成 5 点伤害，打鹿沿用原规则。地裂擦到鹿的身体也算命中，鹿身上会闪出蓝白冲击环。修正北欧箭塔悬空的木板，增加奇美拉嘴边白气卡帧和远征二及以上清怪后红月停滞的恢复处理。
- **R105** 在编年史的「设置」页打开「更新日志」，离线也能查看历次更新。用鼠标滚轮、手柄右摇杆或上下方向键滚动，选择「返回设置」即可回到原来的位置。
- **R104** 修复了树木和地面遮挡王权震怒护罩、冲击波、武器和技能特效的问题。随身金库在回收成功时立即显示数量并计入编年史。没有银行家时先保留金币，遇到银行家后自动存入，包括旧档中各岛尚未入账的金币。
- **R103** 星象仪沿途命中时的闪光和音效更清晰，星柱更快升起并分束淡出。星座保留至引爆，修复了阵面和星柱底部被遮挡的问题。
- **R102** 修复了黄金剑落下时可能漏掉身后贴身敌人的问题。
- **R101** 修复了经典岛上的火焰塔有时没有火油弹可用的问题。
- **R100** 星象仪闪现时可以躲避攻击，沿途的敌人会减速。留在原地的星阵随后引爆，还能击中飞行怪。
- **R99** 航图会显示所选岛屿的资源、祝福和解放进度。解放岛屿后，负面效果消失，祝福保留。
- **R97** 草地可以蔓延到切换祭坛下方了。
- **R96** 升级移速也能让海马滑得更快。修复了按返回键误关航图的问题。
- **R94** 出航选岛时会自动跳过当前岛屿。
- **R93** 黄金剑击中多个敌人时更容易看清。「王权震怒」的冲击波更远，护盾会跟着君主移动。编年史新增检查更新功能。

### 2026-12-29

- **R88** 修复了首次出航可能跳过选岛、抵达二岛后航图仍显示一岛的问题。
- **R87** 狮鹫在出生岛恢复了经典出场动画。
- **R86** 四把武器都能打中成年野猪了。修复了换骑后狮鹫隐形和钱袋扩容后金币、宝石大小异常的问题。
- **R85** 新增骑行、建造铁制灯塔和伐木等随机任务。双人可以一起积累骑行里程。
- **R84** 新增「开门红」「赏金猎人」等天赋。初登新岛或夜间杀敌也能赚金币。
- **R83** 修复了城墙受损后变样、火箭落地后迟迟不消失的问题。

### 2026-12-28

- **R82** 调整了坐骑、神器和武器的钻石解锁价格。
- **R80–R81** 双人可以在同一把键盘上各自选择升级。
- **R79** 战役选单换上了驶向腐化群岛的新帆船插画。
- **R78** 岔路上错过的独有资源，可以在腐化群岛找到。
- **R76–R77** 新增逐级解锁的远征难度和第二章「腐化群岛」。新岛各有祝福或挑战，解放后可消除负面效果。
- **R75** 抵达目的地后再结算升级。返航时，航线和任务进度也能更准确地恢复。
- **R72–R74** 改善了丢冠继位后的进度恢复。双人升级钱袋时不会再影响队友。

### 2026-12-27

- **R71** 阿尔弗雷德的分身会骑上和本体一样的坐骑。
- **R68–R70** 修复了 Steam 已启动却进不了游戏、地狱犬召出的弓手不射箭，以及部分君主技能冷却后仍无法使用的问题。

### 2026-12-25

- **R66–R67** 金币和宝石共用一个钱袋。拥有对应奥林匹斯内容时，还能升级为赫尔墨斯钱袋。
- **R63–R65** 不同航线的资源差异更明显。摧毁山体门可获得额外升级奖励，触发共鸣后也能更快召回分身。
- **R62** 航图支持按方向选岛，已发现的资源有了彩色图标和用途说明。

### 2026-12-24

- **R60–R61** 黄金剑落地后会向上斩出剑气，击中飞行怪。
- **R58–R59** 阿尔弗雷德和分身可以同时出招。修复了海拉的阴兵弓箭落地后迟迟不消失的问题。
- **R56–R57** 编年史支持中英文切换。调整了黄金剑和巨锤的攻击范围，以及星象仪的闪现落点。

### 早期版本

- **R49–R55** 各岛解放奖励分开领取。穿云弩贯穿敌人时更容易看清，黄金剑新增重劈音效。修复了海拉的弓手拉弓却不射箭的问题。
- **R42–R48** 黄金剑可以蓄力重劈，巨锤能打断两侧敌人追击，穿云弩能贯穿整排敌人。武器和君主技能也能享受冷却缩减与共鸣。
- **R29–R41** 地狱三头犬可在坐骑点解锁。坐骑恢复满体力即可继续奔跑。巨锤和星象仪新增雷击、地裂和星芒特效。
- **R19–R28** 返航也可以升级了。修复了登船技能重复扣点、农民登船超员和洛基变身后被招募的问题。
- **R12–R18** 新增黄金剑、穿云弩、星象仪和震地巨锤。可在祭坛换武器，也能随时打开编年史查看各岛资源。
- **R1–R11** 单人或本地双人都能探索分岔航线，查看下一座岛的资源，完成随机任务。支持手柄选岛。

## English

Dates reflect commits to the distribution repository.

### 2027-01-03

- **R135** Added a fallback for campaign confirmation when starting Expedition would otherwise open a classic first island. Highlighting the card alone never selects Expedition.

### 2027-01-02

- **R134** Fixed a griffin visibility issue while riding in Dead Lands. Both monarchs now keep the classic griffin appearance there.
- **R133** Fixed Loki’s Staff getting stuck in a transformed state when Resonance triggered. The reset now rolls when you return to your monarch and takes effect on button release.
- **R132** The hammer now deals 11 damage instead of 22 within 2 units on either side, including targets overlapping your mount. Deer in this area still die in one hit. Outer shockwave and Pegasus landing damage are unchanged.
- **R131** Fixed mixed-wave tracking after reloads and delayed retreats. Mixed troops that have left combat and harmless boars no longer block blood moon recovery. Difficulty settings and existing saves are unchanged.
- **R130** Fixed a stuck blood moon or darkness after all enemies from a portal retaliation were defeated.
- **R129** Fixed excessive knockback when the monarch and clone hit the same enemy with the hammer. Both hits deal damage, with a single launch.
- **R128** Reduced enemy numbers in new Expedition I–V campaigns. Over the first 30 days on the starting island, the five ranks now target about 1.2, 1.5, 1.75, 2 and 2.3 times the Cursed enemy count. Existing campaigns keep their original settings.

### 2027-01-01

- **R127** Fixed dead Crushers continuing to scare builders and villagers into running back and forth after dawn. Existing saves are supported. Both online players should update.
- **R126** During raids, builders and recruits who flee inside the walls wait if enemies still block their return path. Existing saves are supported. Both online players should update.
- **R125** Fixed the clock staying frozen before dawn after a cleared Blood Moon. Existing saves are supported. Two consecutive checks must confirm there are no enemies, retaliation or pending portal spawns. Both online players should update.
- **R124** The upgrade menu shows keyboard and controller controls for solo, local and online play. Use the left stick or D-pad, the bottom face button to confirm and the right one to undo. Online, each player can use WASD and F.
- **R123** After ordinary night raids, enemies outside a wave that the game no longer considers threats no longer block wall repairs. Attacks, petrified enemies and pending retaliation still prevent early repairs.
- **R122** Daily Fortune now drops 2/3/4 coins beside each monarch at dawn. Solo rewards are unchanged.

### 2026-12-31

- **R121** Booming Economy now reads the island castle’s treasury when the banker is unavailable.
- **R120** Pegasus now lands with the hammer’s ground slam and area damage, accompanied by the golden sword’s impact sound. No equipped weapon or extra coin is required. Both online players should update.
- **R119** Fixed builders ignoring damaged walls after a night raid. Walls can request repairs after 12 seconds without threats. Reinforcements or retaliation suspend these requests. Both online players should update.
- **R118** Restored the lower position of the Pocket Vault popup so it stays easier to read in split-screen play.
- **R117** Liberating an island makes its blessing permanent across the campaign and lifts its curse. Purifying a corrupted island lifts both curses. Check Global Blessings in the Chronicle, the chart and liberation notices. Existing campaigns inherit blessings from liberated islands. Both online players should update.
- **R116** Expedition I–V now ease raids on every new island and return. The first four nights use 20%, 40%, 65% and 85% strength, keeping weaker native raids. Regular raids replace blood moons for two nights. Crushers, floaters and knights are capped for four nights. Night five and portal retaliation are unchanged. Reloading or returning within five days of departure preserves the original timer. Existing campaigns are supported. Both online players should update.
- **R115** After a regular night raid, the game rechecks whether builders can safely return to work after 12 seconds without threats. Live enemies, retaliation waves and pending portal spawns still block recovery.
- **R114** Fixed a case where dead enemies could keep builders in hiding after combat. Damaged walls now refresh their appearance when revisiting an island. Fixed an intermittent error when displaying coins in the purse. Both online players should update together.
- **R113** Fixed missing ground fire damage after fire tower projectiles land.
- **R112** Added native online co-op. Install the same version on both PCs and invite a friend via Steam. Each player controls their own weapons, relics and upgrades. The host saves the expedition.

### 2026-12-30

- **R111** Game and Unity versions are logged only. The save prompt still opens if version information is unavailable. Expedition features load after save isolation is verified. The loader can now distinguish plugin revisions. Still remove old copies when updating.
- **R110** The Astrolabe’s starting circle now has a radius of 2.5 instead of 2. Enemies and wildlife hit by the blink or inside the circle are slowed by 85%. Warnings and the blast fade with distance and fall silent when the center moves off screen.
- **R109** New expeditions have higher single-island goals. Spend 300 coins for Big Spender, ride 8,888 m for Nonstop Rider, or cut down 100 trees for Timber Pays. Ongoing expeditions keep their original goals.
- **R108** The Astrolabe damages wildlife along the blink path and at the landing point. Surviving prey are slowed for 4 seconds. The blast kills any deer inside the starting circle.
- **R107** Fixed a local co-op issue where P2 could get stuck on upgrades or spend a point by pressing K. Use U/J for upgrades, H/K for the bottom buttons and L to confirm. From the first upgrade, press U then L to confirm sailing.
- **R106** The Quake Hammer deals 22 damage to enemies and kills deer at your position and up to 2 units on either side. Farther out, enemies still take 5 damage and the usual hunting rules apply. The shockwave now catches deer at the edge of their bodies and flashes a blue-white ring on impact. Fixed floating planks on Norse towers and added recovery for stuck Chimera breath and stalled red moons after combat on Expedition II and above.
- **R105** Open the update log in Chronicle settings to read past updates offline. Scroll with the mouse wheel, right stick or arrow keys. Choose Back to settings to return to the same button.
- **R104** Fixed trees and terrain obscuring Royal Wrath, weapons and other effects. Pocket Vault now shows recovered coins immediately and counts them in the Chronicle. The next available banker deposits any pending coins, including those from other islands in existing saves.
- **R103** Astrolabe hits now have clearer flashes and sound. Star pillars rise faster and fade separately. The constellation stays visible until detonation, and terrain no longer cuts off the circle or pillar bases.
- **R102** Fixed the Golden Sword missing enemies directly behind the monarch at close range.
- **R101** Fixed fire towers sometimes having no ammunition on classic islands.
- **R100** Blinking with the Astrolabe makes you invulnerable and slows enemies in your path. The stars left behind explode shortly afterward, hitting airborne enemies too.
- **R99** The chart shows resources, blessings and liberation status for the selected island. Liberation clears harmful effects and keeps local blessings.
- **R97** Grass can now spread beneath swap shrines.
- **R96** Speed upgrades let the Hippocampus glide faster. Going back no longer closes the chart by mistake.
- **R94** Choosing a destination now skips your current island.
- **R93** Golden Sword hits are easier to see in crowds. The royal shockwave reaches farther and the shield follows you. You can check for updates in the Chronicle.

### 2026-12-29

- **R88** Fixed the first voyage sometimes skipping island selection and leaving the chart on Island I.
- **R87** The griffin’s original arrival animation is back on its home island.
- **R86** All four weapons can hit adult boars. Fixed invisible griffins after switching mounts and incorrectly sized coins and gems in larger purses.
- **R85** New missions include riding, building an iron lighthouse and cutting trees. Co-op partners share riding distance.
- **R84** New talents such as Head Start and Bounty Hunter reward you for reaching new islands or defeating enemies at night.
- **R83** Damaged walls keep their appearance and fire arrows no longer linger on the ground.

### 2026-12-28

- **R82** Adjusted gem prices for mounts, relics and weapons.
- **R80–R81** Both players can choose upgrades independently on one keyboard.
- **R79** The campaign menu now shows a ship sailing toward the Corrupted Isles.
- **R78** You can find resources exclusive to routes you skipped in the Corrupted Isles.
- **R76–R77** Unlock harder expeditions and sail to a second chapter, the Corrupted Isles. Each island brings blessings or challenges. Liberation removes harmful effects.
- **R75** Voyage upgrades apply on arrival. Returning to an island now restores routes and mission progress more reliably.
- **R72–R74** Succession preserves progress more reliably. Upgrading your purse no longer changes your partner’s.

### 2026-12-27

- **R71** Alfred’s clone now rides the same mount as Alfred.
- **R68–R70** Fixed launch failures with Steam already running, summoned archers failing to shoot and some monarch abilities staying unavailable after cooldown.

### 2026-12-25

- **R66–R67** Coins and gems share one purse. With the relevant Olympus content, you can upgrade to the Hermes purse.
- **R63–R65** Routes offer more varied resources. Destroying a cliff portal grants an extra upgrade, and resonance lets you summon your clone again sooner.
- **R62** Navigate the chart by direction and see color icons and descriptions for discovered resources.

### 2026-12-24

- **R60–R61** The Golden Sword now sends an upward slash at flying enemies when it strikes the ground.
- **R58–R59** Alfred and his clone can attack together. Arrows from Hel’s archers no longer linger on the ground.
- **R56–R57** Switch the Chronicle between Chinese and English. Adjusted sword and hammer reach and the Astrolabe’s blink destination.

### Earlier versions

- **R49–R55** Collect liberation rewards separately on each island. Piercing shots are easier to follow, heavy sword strikes have new sounds and Hel’s archers can fire again.
- **R42–R48** Charge a heavy sword strike, stop pursuers on both sides with the hammer or pierce a line of enemies with the crossbow. Cooldown reduction and resonance now apply to weapons and monarch abilities.
- **R29–R41** Unlock Cerberus at a mount spot. Mounts can sprint again as soon as stamina refills. Hammer strikes crack the ground with lightning, and the Astrolabe lights up with stars.
- **R19–R28** Return voyages now offer upgrades. Fixed duplicate boarding skill costs, too many farmers boarding and Loki being recruited while disguised.
- **R12–R18** Choose the Golden Sword, Skybreaker Crossbow, Astrolabe or Quake Hammer at a shrine. Check island resources anytime in the Chronicle.
- **R1–R11** Explore branching routes solo or in local co-op, preview island resources and complete random missions. Controllers support island selection.
