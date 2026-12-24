# 群岛远征 · Kingdom Expedition

[下载 R59 完整版 / Download R59 for Windows x64](https://raw.githubusercontent.com/2046Kylego/KingdomExpedition/refs/heads/main/KingdomExpedition-0.2-Full-R59-2.5.4.zip) · [中文](#中文) · [English](#english)

## R59 更新日志 · What's new

**海拉阴兵**　修复阴兵弓手射出的箭命中后长期留在地面的问题。箭落定后会自动回收，普通弓手的箭不受影响。阴兵出场继续使用原版北欧召唤动画。

**Hel’s warriors**　Arrows fired by ghost archers now disappear shortly after they land. Regular archers’ arrows are unaffected. Summoned warriors keep their original Norse Lands entrance animations.

### 本包同时包含 R58 的分身武器更新 · Also included from R58

阿尔弗雷德分身期间，按一次武器键，本体和分身会从各自的位置同时使用同一把武器。黄金剑、穿云弩、星象仪和震地巨锤都支持。每次合计消耗 1 枚金币，共用一次冷却。分身消失后恢复单人出招。

While Alfred’s clone is active, one button press makes both riders attack from their own positions with the same weapon. This works with the Golden Sword, Skybreaker Crossbow, Astrolabe and Quake Hammer. The pair spends one coin and shares one cooldown. When the clone disappears, only the original rider attacks.

## 中文

《群岛远征》是《王国：两位君主》的非官方战役 MOD，支持单人和本地双人。每次远征的航线和资源分布都会变化。查看航图，挑选下一座岛，完成任务升级君主，带上黄金剑、穿云弩、星象仪或震地巨锤迎战贪婪怪。

**切换语言**　按 **Tab → 设置 → 语言 / Language**，按确认键循环选择「跟随游戏」「简体中文」或「English」。立即生效并自动保存。默认跟随游戏，中文显示简体中文，其他语言显示英文。缺少中文字体时使用英文。启动存档提示始终为双语。

### 安装与开局

1. 需要 Steam 版游戏和相应 DLC。退出游戏，备份原版和远征存档。
2. **首次安装**时，将完整包解压到 `KingdomTwoCrowns.exe` 所在目录。首次启动需要联网，可能要等几分钟。已有加载器时请勿直接覆盖。
3. **从旧版升级**时，将 `BepInEx/plugins/KingdomExpedition` 移出游戏目录备份，只放入新包中同路径的插件文件夹。保留游戏根目录下的 `KingdomExpedition` 存档文件夹。
4. 从 Steam 启动，选「是」进入独立远征档案，选「否」玩原版。切换档案需要重启游戏。
5. 选择远征后，确认 `KingdomExpedition/Startup-R59.log` 本次启动记录中有 `storage redirected verified`。**未见选择框或未确认切换时，请退出，不要读档或新建战役。**
6. 新建战役时，从「经典王国」向左切换一次，选择「群岛远征」。

**操作**　Tab 打开王国编年史。手柄同时按下左右摇杆打开，由一号玩家操作。两位玩家分别按 F / L 使用武器，W / U 使用神器。手柄武器键为 X / □，神器键为 Y / △。

## English

Kingdom Expedition is an unofficial campaign mod for *Kingdom Two Crowns*, playable solo or in local co-op. Each expedition reshuffles routes and resources. Chart your course, complete missions to upgrade your monarch, and fight the Greed with the Golden Sword, Skybreaker Crossbow, Astrolabe or Quake Hammer.

**Language** — Press **Tab → Settings → 语言 / Language**. Press Confirm to cycle through Auto, 简体中文 and English. Changes apply immediately and are saved automatically. Auto uses Simplified Chinese for Chinese game languages and English otherwise. Without a supported Chinese font, the mod uses English. The startup save prompt always shows both languages.

### Installation and first launch

1. You need the Steam game and any applicable DLC. Close the game and back up both save profiles.
2. **Clean install** — Extract the full ZIP beside `KingdomTwoCrowns.exe`. The first launch requires internet access and may take a few minutes. Do not overwrite an existing mod loader.
3. **Upgrading** — Move `BepInEx/plugins/KingdomExpedition` outside the game folder as a backup. Copy only the matching plugin folder from the new ZIP into its place. Keep the separate `KingdomExpedition` save folder in the game root.
4. Launch from Steam. Choose **Yes** for separate Expedition saves or **No** for the original game. Restart to switch profiles.
5. After choosing Yes, look for `storage redirected verified` in the latest launch entries of `KingdomExpedition/Startup-R59.log`. **If the prompt or confirmation is missing, exit without loading or starting a campaign.**
6. For a new campaign, move left once from Classic and select **Expedition**.

**Controls** — Press Tab or click both sticks to open the Royal Chronicle. Player 1 controls it in co-op. P1 and P2 use F and L for weapons, W and U for relics. On controllers, use X / □ for weapons and Y / △ for relics.

---

Steam 2.5.4 为构建基线，R59 尚未在该版本实机验收。R59 targets Steam 2.5.4. Playtesting on that version is still pending.
