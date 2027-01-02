# 群岛远征 · Kingdom Expedition

[下载 R134 完整版 / Download R134 for Windows x64](https://raw.githubusercontent.com/2046Kylego/KingdomExpedition/refs/heads/main/KingdomExpedition-0.2-Full-R134-2.5.4.zip) · [更新日志](UPDATES.md#中文) · [Update history](UPDATES.md#english) · [English](#english)

## 中文

《王国：两位君主》非官方战役 MOD，支持单人、本地双人和原版在线双人。每局自选航线，完成随机任务，搭配天赋和武器。解放前五座岛后，还能前往腐化群岛。

**Windows x64 · Steam 2.5.5**　请下载页首的 R134 完整包。文件名中的 `2.5.4` 是打包时的目标版本，2.5.5 使用同一个包。无需 DLC 即可游玩，部分内容需要对应 DLC。

### 安装与开局

1. 退出游戏，备份原版和远征存档。在 Steam 库右键游戏 → 管理 → 浏览本地文件。
2. 将页首**完整包**解压到当前目录。确认 `BepInEx`、`dotnet` 和 `winhttp.dll` 与 `KingdomTwoCrowns.exe` 同级。已有其他加载器时请勿直接覆盖。
3. 从 Steam 启动，首次加载可能需要几分钟。选「是」进入远征存档，选「否」玩原版。切换存档类型需重启游戏。
4. 选择远征后，确认本次 `KingdomExpedition/Startup-R134.log` 中有 `storage redirected verified`。**没看到选择框或未确认切换成功，请退出游戏，先别读档或开新档。**
5. 新建战役，从「经典王国」向左选「群岛远征」。想挑战远征难度，可从「诅咒」向右切换。

### 在线双人

双方安装相同版本的 MOD，使用相同配置，并确认都有本局所需的 DLC。启动游戏时双方选「是」。房主进入远征后，通过原版 Steam 联机流程邀请好友。进度保存在房主的远征存档中。

双方在各自电脑上用 F 使用武器、W 使用神器。升级时用 WASD 选择、F 确认，两人都确认后出航。联机时打开编年史不会暂停游戏。

**联机测试进度**　已在 2.5.3 本机双开测试，使用两个独立 Steam 账号联机仍待验证。

### 岛屿词条

未解放时，正负词条仅在本岛生效。解放后，祝福永久惠及本档所有岛屿，负面词条清除。回岛不会重复叠加。进入腐化群岛保留五项祝福，净化每座腐化岛可清除该岛两项负面词条。在编年史切到「全局祝福」查看效果和来源。旧档自动继承，联机以房主存档为准。

### 常用操作

| 操作 | 键盘 | 手柄 |
| --- | --- | --- |
| 打开编年史 | Tab | 同时按下左右摇杆 |
| 切换栏目 | Q / E | LB / RB 或 L1 / R1 |
| 选岛、确认 | 方向键，回车或空格 | 十字键，A 或 × |
| 武器、神器 | 1P 用 F、W，2P 用 L、U | X、Y 或 □、△ |

本地双人时由 1P 操作编年史。升级时，单人、本地 1P 和联机双方都用 W/S 选升级、A/D 选底栏、F 确认。联机双方各用自己的设备。本地 2P 用 U/J 选升级、H/K 选底栏、L 确认。手柄用十字键或左摇杆选择，下方面键确认，右侧面键撤销。从第一项按上可直达「确认出航」，双人需分别确认。

### 版本升级

按 **Tab → 设置** 可查看离线更新日志、检查更新或切换语言。用鼠标滚轮、右摇杆或上下方向键滚动日志，选择「返回设置」即可返回。更新需手动安装。无法下载时可加入 QQ 群 **625358819**。

退出游戏，将 `BepInEx/plugins/KingdomExpedition` 移出游戏目录备份，再从新包复制同路径的插件文件夹。**保留游戏根目录下的 `KingdomExpedition` 存档文件夹。**

<details>
<summary>首次启动下载失败或旧档航图异常</summary>

- **运行库下载失败**　仅当提示 Unity 6000.3.8f1 或 6000.3.8.zip 时，退出游戏，下载[离线运行库](https://raw.githubusercontent.com/2046Kylego/KingdomExpedition/refs/heads/main/6000.3.8.zip)。备份同名旧文件，将 ZIP 原样放到 `BepInEx/unity-libs/6000.3.8.zip`，缺少文件夹可新建。不要解压，从 Steam 重启。
- **已到二岛，航图仍显示一岛**　先备份 `KingdomExpedition/Saves` 和 `current-profile.txt`，再重读原档。如提示补选路线，按原路线选「是」进入 II-A，或「否」进入 II-B。确认后路线锁定。取消可继续玩，但暂不记录岛屿任务和远征进度。

</details>

## English

Kingdom Expedition is an unofficial campaign for *Kingdom Two Crowns* with solo, local co-op and native online co-op. Choose your route, complete random missions and combine talents with weapons. Liberate the first five islands to sail to the Corrupted Isles.

**Windows x64 · Steam 2.5.5** — Use the R134 Full download at the top of this page. The `2.5.4` in the filename is the original build target. The same package is used for 2.5.5. DLC is optional and unlocks its own content.

### Install and play

1. Close the game and back up both save profiles. Right-click the game in Steam → Manage → Browse local files.
2. Extract the **Full package** linked above. Check that `BepInEx`, `dotnet` and `winhttp.dll` sit beside `KingdomTwoCrowns.exe`. Avoid overwriting another loader.
3. Launch from Steam. The first launch may take a few minutes. Choose **Yes** for Expedition saves or **No** for vanilla. Restart to switch profiles.
4. For Expedition, check the latest run in `KingdomExpedition/Startup-R134.log` for `storage redirected verified`. **If the prompt or confirmation is missing, quit before loading or starting a campaign.**
5. Start a campaign and move left from Classic Kingdom to Kingdom Expedition. For Expedition difficulties, move right from Cursed.

### Online co-op

Use the same mod version and configuration on both PCs. Both players need the DLC used by the campaign. Choose **Yes** at startup on both PCs. The host loads Expedition and invites a friend through Steam as usual. The host keeps the campaign save.

Each player uses F for weapons and W for relics on their own PC. Use WASD and F for upgrades. Both players must confirm to sail. The Chronicle does not pause online play.

**Online testing** — We tested two local game instances on 2.5.3. Testing with two separate Steam accounts is still pending.

### Island traits

Traits apply locally until liberation. Each blessing then lasts across the campaign, and the island’s curse is lifted. Revisiting never stacks a blessing twice. Keep all five blessings in the Corrupted Isles and purify each island to lift both local curses. Open Blessings in the Chronicle to see effects and origins. Existing saves inherit progress. Online co-op uses the host’s campaign.

### Controls

| Action | Keyboard | Controller |
| --- | --- | --- |
| Open Chronicle | Tab | Click both sticks together |
| Switch tabs | Q / E | LB / RB or L1 / R1 |
| Choose island, confirm | Arrows, Enter or Space | D-pad, A or × |
| Weapon, relic | P1 F, W · P2 L, U | X, Y or □, △ |

P1 controls the Chronicle in local co-op. For upgrades, solo players, local P1 and both online players use W/S to select upgrades, A/D to select buttons and F to confirm. Local P2 uses U/J, H/K and L. On a controller, use the D-pad or left stick to move, the bottom face button to confirm and the right face button to undo. Press up on the first upgrade to select Set sail. In co-op, both players must confirm.

### Upgrade

Open **Tab → Settings** to read the offline update log, change language or check for updates. Scroll with the mouse wheel, right stick or arrow keys. Choose **Back to settings** to return. Install updates manually.

Close the game. Move `BepInEx/plugins/KingdomExpedition` outside the game folder as a backup, then copy just that folder from the new package into its place. **Keep the separate `KingdomExpedition` save folder in the game root.**

<details>
<summary>First launch download failure or incorrect island on the chart</summary>

- **Library download failed** — Only for Unity 6000.3.8f1 or a request for 6000.3.8.zip, quit and download the [offline libraries](https://raw.githubusercontent.com/2046Kylego/KingdomExpedition/refs/heads/main/6000.3.8.zip). Back up any existing ZIP. Place the unopened file at `BepInEx/unity-libs/6000.3.8.zip`, creating the folder if needed. Restart from Steam.
- **Chart still shows Island I after reaching Island II** — Back up `KingdomExpedition/Saves` and `current-profile.txt`, then reload. If prompted, restore your original route with Yes for II-A or No for II-B. Confirming locks the route. Cancel lets you play but pauses island mission and expedition progress tracking.

</details>
