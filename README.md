# 群岛远征 · Kingdom Expedition

[下载 R97 完整版 / Download R97 for Windows x64](https://raw.githubusercontent.com/2046Kylego/KingdomExpedition/refs/heads/main/KingdomExpedition-0.2-Full-R97-2.5.4.zip) · [近期更新](#近期更新) · [Recent updates](#recent-updates) · [中文](#中文) · [English](#english)

[离线运行库 / Offline Unity libraries · 6000.3.8.zip · 2.89 MB](https://raw.githubusercontent.com/2046Kylego/KingdomExpedition/refs/heads/main/6000.3.8.zip)

**Full 完整包要解压，离线运行库保留 ZIP 原样。** Extract the Full package. Keep the optional library ZIP intact.

## 中文

《群岛远征》是《王国：两位君主》的非官方战役 MOD，支持单人和本地双人。每次远征的航线和资源分布都会变化。查看航图，挑选下一座岛，完成任务升级君主，带上黄金剑、穿云弩、星象仪或震地巨锤迎战贪婪怪。

### 近期更新

**R97 · 祭坛与草地**

- 草地现在可以蔓延到武器、神器和君主切换祭坛下方。猎物的出现条件保持不变。

<details>
<summary>查看 R84 至 R96 的更新</summary>

**R96 · 海马滑行**

- 每升一级移速，海马的滑行速度上限提高 10%，满级共提高 30%。
- 修复了在出航地图上按返回键时可能误关地图的问题。

**R94 · 出航选岛**

- 选择目的地时，光标会自动跳过所在岛屿。仍可在编年史中查看本岛信息。

**R93 · 战斗与界面**

- 黄金剑一击命中多个敌人时，每个敌人都会闪光。
- 「王权震怒」的冲击波范围扩大，护盾会跟随君主移动，触发时新增音效。
- 金库提示会跟随游戏内的语言设置。现在也可以在编年史中手动检查更新。

**R88 · 首次出航**

- 修复了过早确认可能跳过选岛，抵达第二座岛后航图仍显示在第一座岛的问题。

**R87 · 狮鹫出场**

- 狮鹫在出生岛恢复经典出场动画，其他岛屿仍可使用主题外观。

**R86 · 武器与钱袋**

- 四把武器现在都能击中成年野猪。黄金剑和震地巨锤新增命中特效。
- 修复了换骑后狮鹫可能隐形的问题。扩容钱袋时，金币和宝石保持原有大小。

**R85 · 远征任务**

- 新增 6 项任务，包括骑行 3,000 米、建造铁制灯塔和砍倒 50 棵树。双人骑行里程合计。
- 新远征从 29 项任务中随机抽取 15 项，旧档保留原任务表。

**R84 · 天赋扩充**

- 新增 8 个天赋，调整 6 个已有天赋。「开门红」在首次登上新岛时奖励金币，「赏金猎人」按每夜击杀数发放赏金。
- 「Kingdom One Crown」仅在双人出航时出现。旧档保留原天赋池。

</details>

**检查更新**　按 Tab 打开编年史，选择「设置 → 检查更新」。检查不会自动安装更新。若无法连接，可复制 QQ 群号 **625358819**。请退出游戏后按下方说明升级。

**天赋收益**　首次登陆新岛时，开门红掉落 10 枚金币。日进斗金每天黎明掉落 2/3/4 枚。赏金猎人按每夜击杀结算，每 30/25/20 名敌人奖励 1 枚，每夜最多 8/12/15 枚。三项收益全档共享，记得拾取金币。按 Tab 打开「君主成长」可查看累计掉落。

**新档资源**　每条五岛航线上的资源不重复。分岔时，两座岛可能有共同资源。只在另一座岛出现的资源，要等进入腐化群岛才能补。旧档保留原来的资源分布。

**远征Ⅰ～Ⅴ**　新建战役时，在难度栏从「诅咒」向右切换。远征Ⅰ直接开放，通关后依次解锁下一档。旧战役保留原有难度和波次规则。解放首章五座岛后，可从航图继续前往「腐化群岛」。

**切换语言**　按 **Tab → 设置 → 语言 / Language**，按确认键循环选择「跟随游戏」「简体中文」或「English」。立即生效并自动保存。默认跟随游戏，中文显示简体中文，其他语言显示英文。缺少中文字体时使用英文。启动存档提示始终为双语。

### 安装与开局

1. 需要 Steam 版游戏。无 DLC 也可远征，扩展内容需要对应 DLC。退出游戏，备份原版和远征存档。
2. **首次安装**时，右键 Steam 库里的游戏 → 管理 → 浏览本地文件。把上方 **Full** 包放到这里，右键选「解压到当前文件夹」，取消「新建同名文件夹」。也可以打开压缩包，把里面的全部文件和文件夹一起拖进来。已有其他加载器时请勿直接覆盖。
   - 检查 `KingdomTwoCrowns.exe` 旁边能直接看到 `BepInEx`、`dotnet` 和 `winhttp.dll`。如果只看到一个 Full 文件夹，打开它，把里面的内容全部移到游戏目录。
   - 请用页首的完整包链接。GitHub 的 Code → Download ZIP 会额外套一层仓库目录，里面还有压缩包。
3. **从旧版升级**时，将 `BepInEx/plugins/KingdomExpedition` 移出游戏目录备份，只放入新包中同路径的插件文件夹。保留游戏根目录下的 `KingdomExpedition` 存档文件夹。
4. 从 Steam 启动，选「是」进入独立远征档案，选「否」玩原版。切换档案需要重启游戏。
5. 选择远征后，确认 `KingdomExpedition/Startup-R97.log` 本次启动记录中有 `storage redirected verified`。**未见选择框或未确认切换时，请退出，不要读档或新建战役。**
6. 新建战役时，从「经典王国」向左切换一次，选择「群岛远征」。

**旧档续玩**　先备份整个 `KingdomExpedition/Saves` 和 `current-profile.txt`，再从原槽继续。如果已经到二岛，航图却仍显示一岛，先重读原档。核验通过后会优先恢复首航快照。若缺少选择记录并出现补选提示，请按原路线选择「是」进入 II-A，或「否」进入 II-B。确认后自动备份并锁定路线，已有地块保持不变。选择「取消」仍能继续玩远征。分支待核对时，已生效升级保留，岛屿任务和远征记录写入暂缓。

### 首次启动与离线补丁

首次启动会联网下载运行库并生成文件，可能需要几分钟。已经能玩的可以跳过。若黑框提到 `6000.3.8.zip` 并报 `End of Central Directory record could not be found`，加载器读到了无效的 ZIP。它会重复使用同名文件，单纯重启可能仍然失败。

1. 退出游戏。确认黑框显示 Unity **6000.3.8f1** 或请求 **6000.3.8.zip**。其他版本请勿改名套用。
2. 下载页首离线运行库，**不要解压**。打开游戏目录下的 `BepInEx`，没有 `unity-libs` 就新建。把旧的同名 ZIP 移到别处备份，再放入新文件。也可在第一次启动前放好，跳过这次下载。
3. 检查路径为 `BepInEx/unity-libs/6000.3.8.zip`，去掉下载器加的 `(1)`。从 Steam 重启，按上面的第 4–6 步开局。

仍有问题请提供游戏和 MOD 版本、`BepInEx/LogOutput.log` 第一处错误附近的几行，遮住个人信息。若进岛后才报错，先备份存档并保留启动日志，离线补丁只处理运行库下载问题。

### 操作

　Tab 打开王国编年史。手柄同时按下左右摇杆打开，由一号玩家操作。用 Q / E 或左右肩键 LB / RB（L1 / R1）切换栏目。方向键或十字键在栏目内移动。航图上左右换列，上下换岛，按回车、空格或 A / × 确认。

双人升级页中，1P 用 W/S 上下、A/D 左右、F 确认，2P 用 U/J 上下、H/K 左右、L 确认。上下选择升级，左右切换底栏按钮。

两位玩家分别按 F / L 使用武器，W / U 使用神器。手柄武器键为 X / □，神器键为 Y / △。

## English

Kingdom Expedition is an unofficial campaign mod for *Kingdom Two Crowns*, playable solo or in local co-op. Each expedition reshuffles routes and resources. Chart your course, complete missions to upgrade your monarch, and fight the Greed with the Golden Sword, Skybreaker Crossbow, Astrolabe or Quake Hammer.

### Recent updates

**R97 · Grass under shrines**

- Grass can now spread beneath weapon, relic and ruler swap shrines. Wildlife spawn conditions are unchanged.

<details>
<summary>View updates from R84 through R96</summary>

**R96 · Hippocampus glide**

- Each movement speed upgrade raises the Hippocampus’s maximum glide speed by 10%, up to 30% at full level.
- Fixed an issue where pressing Back could close the sailing chart unexpectedly.

**R94 · Island selection**

- The cursor skips your current island when you choose a destination. You can still inspect it in the Chronicle.

**R93 · Combat and interface**

- Each enemy struck by a single Golden Sword swing now flashes on impact.
- Royal Wrath now sends out a wider shockwave. Its shield follows the monarch, and a new sound plays when it activates.
- Vault notices follow your language setting. You can now check for updates in the Chronicle.

**R88 · First voyage**

- Fixed an issue where confirming early could skip route selection and leave the chart showing Island I after landing on Island II.

**R87 · Griffin arrival**

- Griffins use their classic arrival animation on their starting island. Other islands can still use themed appearances.

**R86 · Weapons and purses**

- All four weapons can now hit adult boars. The Golden Sword and Quake Hammer have new hit effects.
- Fixed a visibility issue when switching to a griffin. Coins and gems now stay the same size when you upgrade your purse.

**R85 · Expedition missions**

- Six new missions include riding 3,000 m, building an iron lighthouse and felling 50 trees. Both riders contribute to the distance in co-op.
- New expeditions draw 15 missions from a pool of 29. Existing runs keep their mission list.

**R84 · Talents**

- Added eight talents and adjusted six. Head Start rewards your first landing on each new island. Bounty Hunter pays for nightly kills.
- Kingdom One Crown only appears when sailing in co-op. Existing runs keep their original talent pool.

</details>

**Check for updates**　Press Tab and choose **Settings → Check for updates** in the Chronicle. Checks are manual and never install updates automatically. If the connection fails, you can still copy QQ group **625358819**. Exit the game before upgrading.

**Talent income**　Head Start drops 10 coins on first arrival at each new island. Daily Fortune drops 2/3/4 coins at dawn. Bounty Hunter pays 1 coin per 30/25/20 enemies killed overnight, capped at 8/12/15 coins per night. Pick up the drops and check the shared totals under **Tab → Growth**.

**New campaigns**　Each resource appears at most once along your five-island route. Two options can share some resources. Anything exclusive to the island you skip will have to wait until The Corrupted Isles. Existing campaigns keep their original layouts.

**Expedition I–V**　Start a new campaign and move right from Cursed on the difficulty screen. Expedition I is available immediately. Clear each tier to unlock the next. Existing campaigns keep their difficulty and wave rules. After liberating the first five islands, open the chart to continue to The Corrupted Isles.

**Language** — Press **Tab → Settings → 语言 / Language**. Press Confirm to cycle through Auto, 简体中文 and English. Changes apply immediately and are saved automatically. Auto uses Simplified Chinese for Chinese game languages and English otherwise. Without a supported Chinese font, the mod uses English. The startup save prompt always shows both languages.

### Installation and first launch

1. You need the Steam game. DLC is optional and adds its own content. Close the game and back up both save profiles.
2. **Clean install** — Right-click the game in Steam → Manage → Browse local files. Put the **Full** ZIP here and choose **Extract Here**. Disable automatic subfolder creation. Alternatively, open the ZIP and drag all its contents into this directory. Do not overwrite another loader.
   - Check that `BepInEx`, `dotnet` and `winhttp.dll` sit beside `KingdomTwoCrowns.exe`. If you see a Full folder instead, move everything inside it up to the game directory.
   - Use the Full link above. Code → Download ZIP wraps the repository and its archives in another folder.
3. **Upgrading** — Move `BepInEx/plugins/KingdomExpedition` outside the game folder as a backup. Copy only the matching plugin folder from the new ZIP into its place. Keep the separate `KingdomExpedition` save folder in the game root.
4. Launch from Steam. Choose **Yes** for separate Expedition saves or **No** for the original game. Restart to switch profiles.
5. After choosing Yes, look for `storage redirected verified` in the latest launch entries of `KingdomExpedition/Startup-R97.log`. **If the prompt or confirmation is missing, exit without loading or starting a campaign.**
6. For a new campaign, move left once from Classic and select **Expedition**.

**Existing campaigns**　Back up `KingdomExpedition/Saves` and `current-profile.txt`, then continue in the same slot. If you landed on Island II but the chart still shows Island I, reload your save. The mod checks for a matching first voyage snapshot. If prompted to restore your route, choose Yes for II-A or No for II-B. Confirmation backs up the record and locks the route. Existing terrain stays unchanged. Cancel to keep playing Expedition. Until the route is verified, existing upgrades remain active while island tasks and Expedition writes pause.

### First launch and offline libraries

Allow a few minutes for the first download and file generation. Skip this section if the mod works. If the console reports `End of Central Directory record could not be found` for `6000.3.8.zip`, the loader found an invalid ZIP and may reuse it on every launch.

1. Close the game. Check for Unity **6000.3.8f1** or a request for **6000.3.8.zip**. Do not rename it to match a different version.
2. Download the offline libraries above. **Keep the ZIP intact.** Create `unity-libs` inside `BepInEx` if needed. Move the old ZIP elsewhere as a backup and put the new one in its place. You can also do this before first launch to skip the library download.
3. Check the exact path, `BepInEx/unity-libs/6000.3.8.zip`. Remove any suffix such as `(1)`. Relaunch from Steam and follow steps 4–6 above.

If it still fails, share the game and mod versions and the first error from `BepInEx/LogOutput.log` with personal details hidden. For errors after entering an island, back up your saves and keep the startup log. This patch only supplies the Unity libraries.

### Controls

Press Tab or click both sticks to open the Royal Chronicle. Player 1 controls it in co-op. Switch tabs with Q / E or LB / RB (L1 / R1). Use the arrow keys or D-pad within each tab. On the chart, move left or right between columns and up or down within a column. Confirm with Enter, Space or A / ×.

On the co-op upgrade screen, P1 uses WASD and confirms with F. P2 uses UJHK and confirms with L. Move up/down to select upgrades and left/right to switch footer buttons.

P1 and P2 use F and L for weapons, W and U for relics. On controllers, use X / □ for weapons and Y / △ for relics.

---

Steam 2.5.4 为构建基线，R97 尚未在该版本实机验收。 R97 targets Steam 2.5.4. Playtesting on that version is still pending.
