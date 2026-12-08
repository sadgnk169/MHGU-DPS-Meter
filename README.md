# MHGU DPS Meter

[中文](#zh) | [English](#en)

[![MHGU DPS Meter](docs/demo.jpg)](docs/demo.jpg)

<a id="zh"></a>
## 中文

《怪物猎人 GU》（Monster Hunter Generations Ultimate）1.4.0 的 Forge DPS 面板插件，显示四名玩家的整场累计伤害、总伤害、秒伤和百分比。

需要先安装 **Forge 1.5.1** 前置：[https://github.com/Lawrence-al/forge](https://github.com/Lawrence-al/forge)

### 数据说明

- 插件统计本机游戏能够处理到的命中，自己的伤害最准确；
- 主机端通常能看到较完整的队伍伤害；作为客机加入时，其他玩家的伤害更依赖网络同步，可能出现延迟、缺失或数值不准确；
- 请不要把客机端显示的其他玩家数据当作精确结算依据。

### 使用提醒

DPS 统计可能让部分玩家感到压力或不适。联机时请尊重队友，不要用数据指责、嘲讽或强迫他人；和路人游玩时，建议先询问对方是否介意，或暂时关闭面板。

### 兼容的伤害显示

本版只有一个 NRO：`mhgu_dps_meter.nro`，已分别测试兼容：

- [FF14-style Damage Text v011](https://gamebanana.com/mods/727751)
- [Damage Numbers r30](https://gamebanana.com/mods/725408)
- [MHGU Attack Damage Display](https://github.com/Lawrence-al/mhgu-attack-damage-display)
- 单独使用

1.4.4 起，**其它 Forge 模组先在同一入口挂了钩也能共存**：本插件只在入口已经被改写成
Forge 挂钩或跳转时接在其后继续挂钩（日志会打 `already hooked …; chaining`），
不再因为"入口已被改过"就整体放弃安装。例如双刀的 Heavenly Blade Dance 与本插件
同时启用即可正常工作；只有入口字节既不是挂钩也不是跳转（通常意味着游戏版本不对）才会拒绝装钩子。

### 安装

1. 安装 Forge 1.5.1 前置；
2. 把 `romfs` 目录放到 MHGU 的 mod 目录，确保包含：
   - `romfs/nativeNX/plugins/mhgu_dps_meter.nro`
   - `romfs/nativeNX/forge/fonts/NotoSansSC-Medium.otf`
3. 把 `conf/mhgu_dps_meter.ini` 放到 MHGU 当前用户的存档根目录，或首次运行时让插件自动生成；
4. 完全退出并重启游戏；
5. 在 Forge 菜单中确认 `Enable DPS meter` 已开启。

### 使用

- 面板默认显示在画面左侧、玩家名字下方；
- 默认行标签为 `You / P1 / P2 / P3 / P4`；
- 行按伤害从高到低排列；
- 换区会保留 DPS 累计，结算或保存画面出现约 60 帧（视帧率约 1–2 秒）后自动清零；
- **任务结束时冻结**：通关、失败或时间到后，用时、伤害、命中、DPS 和曲线整体停在结束瞬间，
  结算画面出现后才清零；
- **计时起点可选**：默认从任务开始计时（`dps_timer_from_quest_start = true`），
  面板一进任务就显示，用时与游戏右上角任务倒计时一致（含接任务后的赶路时间）；
  在设置页取消 `Start timer at quest start`（或 Purple-lib 第 3 页把“计时起点”设为“首次命中”）
  则改为第一次命中后计时，DPS 按命中后的时间计算，且**游戏暂停时计时一起暂停、恢复后继续**；
- **多人联机计时**（1.4.3 起）：两人及以上时，计时启动后改用插件自己的时间累计，
  **换区不再停表**；单人仍按上面的规则跟随游戏任务倒计时（换区、暂停都会停表）。
  任务结束后照常冻结，结算画面出现后才清零；
- **计时兜底**（1.4.3 起）：第一次命中时若游戏任务计时没有走动，本局自动改用插件时间计时，
  从这次命中开始；此后同样不受游戏任务倒计时影响；
- **联机时的行颜色与曲线**：每名玩家的武器图标和曲线颜色按各自的 HUD 颜色显示；
  任务开始模式下玩家行一进任务就以 0 伤害列出，**整局没有造成过伤害的玩家不画曲线**；
  后出手的玩家曲线从图表最左端连续画出（命中前是贴底的 0 伤害段），不会在前面留空缺；
- 曲线填充（`dps_curve_fill`）1.4.2 起按少量折线锚点一次性绘制，联机满编四人也几乎不额外占用帧时间；
  1.4.4 起折线与填充共用同一批锚点（每行最多 24 段），填充上边界与曲线严格贴合，
  不会再出现填充超出曲线或填充缺一块；
- 单人任务也会显示；两名及以上玩家时显示底部全队统计；
- 关闭统计：在 Forge 菜单取消 `Enable DPS meter`，或把 INI 的 `enabled` 改为 `false`；
- 重置本轮数据：使用 Forge 菜单中的 `Reset DPS`。
- 打开设置页时会在配置的位置显示一份带 `PREVIEW` 角标的假数据面板，任务外也能预览位置、透明度、曲线和显示项；主机 1080p 与掌机 720p 自动缩放。

### Purple-lib（可选）

1.3.0 起支持 [Purple-lib](https://gamebanana.com/mods/740376)：安装 Purple-lib 后，游戏开始菜单的 **Options > Mod Options** 里会出现 `MHGU DPS Meter` 页，可以直接调整 21 项常用设置（显示项、武器图标、玩家名字、图表、百分比条、面板位置、面板大小、背景开关、计时起点、重置 DPS、恢复默认设置），每一行都有底部说明，改动即时生效，关闭窗口后自动写回 `mhgu_dps_meter.ini`。

Purple-lib 不是必需的。没有安装时插件行为与之前完全一致，Forge 设置页仍然可用。

### 配置

配置文件是存档根目录的 `mhgu_dps_meter.ini`，也可以在 Forge → Plugin UI → `MHGU DPS Meter` 中修改。

手动修改或删除 INI 后，需要完全退出游戏再启动；Forge 菜单中的修改会实时预览。

```ini
[display]
; DPS 统计总开关。关闭后不统计伤害，也不会显示 DPS 面板。
enabled = true

; DPS 面板使用的字体。default = 随插件提供的 NotoSansSC 中文字体；
; 也可以填 TTF/OTF 文件名，并把文件放到 romfs/nativeNX/forge/fonts/。
font_file = default

[dps]
; 是否绘制面板的黑色背景。
dps_show_background = true

; 黑色背景透明度，0 = 完全透明，255 = 完全不透明。
dps_background_alpha = 180.0

; 面板大小倍率，0.5 = 50%，3.0 = 300%；不影响位置。
dps_scale = 1.0

; 是否显示面板顶部的 DPS 计时。
dps_show_timer = true

; 计时起点：true = 从任务开始时计时（默认），与游戏右上角任务倒计时一致，包含赶路时间；
; false = 第一次命中后开始计时，DPS 按命中后的时间计算。
dps_timer_from_quest_start = true

; 是否显示每名玩家的总伤害。
dps_show_damage = true

; 是否显示每名玩家的伤害百分比。
dps_show_percent = true

; 是否显示每名玩家的每秒伤害（秒伤）。
dps_show_dps = true

; 是否在玩家名字后面显示命中次数，例如 12h。
; 开启后会强制使用上下两行样式。
dps_show_hits = false

; true = 显示游戏内玩家名称；false = 显示 You/P1/P2/P3/P4。
dps_show_names = false

; true = 秒伤、总伤、百分比以同一字号排在右侧同一行；
; false = 保持总伤上排、秒伤下排的两行形式。
dps_inline_stats = true

; true = 在底部显示全队总伤害和全队秒伤（红色）。
dps_show_team = true

; 面板左上角 X 坐标，720p 基准像素；默认 16。
dps_offset_x = 16.0

; 面板左上角 Y 坐标，720p 基准像素；默认 340。
dps_offset_y = 340.0

; true = 显示上方累计伤害曲线图。
dps_show_curve = true

; 曲线面板宽度，720p 基准像素，允许 220～600；默认 270。
dps_curve_width = 270.0

; 上方曲线图高度，720p 基准像素，允许 55～200。
dps_curve_height = 55.0

; 是否在曲线下方画同色半透明填充。
dps_curve_fill = true

; 是否在玩家名字下方显示同色百分比进度条。
dps_show_percent_bar = true

; true = 显示武器图标；false = 完全关闭图标。
dps_show_weapon = true
```

### 许可证

插件代码使用 MIT License，见 `LICENSE`。内置 Noto Sans SC 字体使用 SIL Open Font License 1.1，见 `OFL.txt`。

### 开发资料

内存偏移、Hook 流程、猎猫类型调查的失败实验、NRO 重定位检查和原始诊断日志都在 [research/](research/README.md)，供维护者和想用 Forge 做类似插件的人参考。

<a id="en"></a>
## English

A Forge DPS overlay for **Monster Hunter Generations Ultimate (MHGU) 1.4.0**. It shows the whole-party cumulative damage chart, total damage, DPS, and percentage for up to four players.

Requires **Forge 1.5.1**: [https://github.com/Lawrence-al/forge](https://github.com/Lawrence-al/forge)

### Data accuracy

- The meter counts hits the local game can process; your own values are the most accurate.
- The host usually sees more complete party damage. When joining as a guest, other players' damage depends more on network synchronization and may be delayed, incomplete, or inaccurate.
- Do not treat guest-side values for other players as exact results.

### Fair play

DPS meters can make some players uncomfortable. Please respect your teammates and do not use the data to blame, mock, or pressure others. When playing with random players, consider asking first or turning the panel off.

### Damage display compatibility

This release has a single NRO, `mhgu_dps_meter.nro`, tested with:

- [FF14-style Damage Text v011](https://gamebanana.com/mods/727751)
- [Damage Numbers r30](https://gamebanana.com/mods/725408)
- [MHGU Attack Damage Display](https://github.com/Lawrence-al/mhgu-attack-damage-display)
- Standalone use

Since 1.4.4 other Forge mods can hook the same entry point first and still coexist: when the
entry has already been rewritten into a Forge hook or a branch, this plugin chains on top of it
(logged as `already hooked …; chaining`) instead of refusing to install any hooks. For example,
the Dual Blades *Heavenly Blade Dance* mod works alongside this one. Hooks are only refused when
the bytes are neither a hook nor a branch, which normally means the game version does not match.

### Installation

1. Install the Forge 1.5.1 prerequisite.
2. Copy the `romfs` directory into the MHGU mod directory, including:
   - `romfs/nativeNX/plugins/mhgu_dps_meter.nro`
   - `romfs/nativeNX/forge/fonts/NotoSansSC-Medium.otf`
3. Copy `conf/mhgu_dps_meter.ini` to the MHGU save root, or let the plugin create it on first launch. 
4. Fully exit and restart the game.
5. Enable `Enable DPS meter` in the Forge menu.

### Usage

- The panel appears on the left, below the player/party names.
- Default labels are `You / P1 / P2 / P3 / P4`. 
- Rows are sorted by damage, highest first.
- Area changes keep DPS totals;  Data clears about 60 frames (roughly 1–2 seconds depending on frame rate) after the save/result screen appears.
- **Quest-end freeze**: when the quest ends (clear, fail, or time up), the timer, damage, hits, DPS and chart all stop at the end moment and stay visible until the result screen clears them.
- **Timer start option**: timing starts at quest start by default (`dps_timer_from_quest_start = true`); the panel appears as soon as you enter the quest and matches the in-game quest countdown (including travel time). Turn off `Start timer at quest start` (or set Purple-lib's "Timer start" row to "First hit") to time from the first hit instead; DPS is then computed from the first-hit time and the timer also pauses while the game is paused.
- **Multiplayer timing** (since 1.4.3): with two or more players the timer switches to the plugin's own clock once it starts, so **an area change no longer pauses the timer**. Single player keeps following the in-game quest countdown as described above (pauses on area changes and while the game is paused). The quest-end freeze is unchanged.
- **Timer fallback** (since 1.4.3): if the in-game quest timer has not moved by the time of your first hit, that run switches to the plugin's own clock and starts counting from that hit, and is from then on independent of the in-game countdown.
- **Row colors and chart in multiplayer**: each player's weapon icon and chart line use that player's own HUD color. In quest-start mode every player row is listed at 0 damage as soon as the quest begins, players who never dealt damage draw no chart line, and a player who starts attacking later gets a continuous line from the left edge of the chart (flat at 0 damage before their first hit) instead of a gap.
- Since 1.4.2 the chart fill (`dps_curve_fill`) is drawn from a few chart anchors in a single pass, so it costs almost no extra frame time even with a full four-player party. Since 1.4.4 the line and the fill share the same anchors (at most 24 segments per row), so the fill's top edge follows the line exactly and can no longer overshoot it or leave a gap.
- Single-player quests are supported; the team summary appears with two or more players.
- To disable the overlay, turn off `Enable DPS meter` or set `enabled = false` in the INI.
- To reset the current run, use `Reset DPS` in the Forge menu.
- While a settings page is open, a mock panel with fixed data and a `PREVIEW` badge is drawn at the configured position, so layout, opacity, chart and display toggles can be previewed outside quests. It scales automatically between 720p handheld and 1080p docked.

### Purple-lib (optional)

Version 1.3.0 supports [Purple-lib](https://gamebanana.com/mods/740376). With Purple-lib installed, **Options > Mod Options** in the game's start menu gains an `MHGU DPS Meter` page with 21 common settings (display toggles, weapon icons, player names, chart, percent bar, panel position, overlay size, background toggle, timer start, Reset DPS, Reset settings). Every row has a help-bar line, changes apply immediately, and closing the window saves them to `mhgu_dps_meter.ini`.

Purple-lib is not required. Without it the plugin behaves exactly as before and the Forge settings page still works.

### Configuration

The INI file is `mhgu_dps_meter.ini` in the MHGU save root. It can also be edited from Forge → Plugin UI → `MHGU DPS Meter`.

After editing the INI manually, fully restart the game. Menu changes preview immediately.

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Enable damage tracking and the panel |
| `font_file` | `default` | Bundled Noto Sans SC, or a TTF/OTF filename |
| `dps_show_background` | `true` | Draw the panel's black background |
| `dps_background_alpha` | `180.0` | Background opacity, 0–255 |
| `dps_scale` | `1.0` | Panel size multiplier, 0.5–3.0; position unchanged |
| `dps_show_timer` | `true` | Show elapsed timer |
| `dps_timer_from_quest_start` | `true` | `true`: time from quest start (matches in-game countdown); `false`: from first hit |
| `dps_show_damage` | `true` | Show total damage |
| `dps_show_percent` | `true` | Show percentage |
| `dps_show_dps` | `true` | Show DPS |
| `dps_show_hits` | `false` | Show hit count; forces the two-line layout |
| `dps_show_names` | `false` | Show in-game names instead of slot labels |
| `dps_inline_stats` | `true` | DPS/total/percentage on one line |
| `dps_show_team` | `true` | Show the team summary row |
| `dps_offset_x` | `16.0` | Panel X position, 720p reference |
| `dps_offset_y` | `340.0` | Panel Y position, 720p reference |
| `dps_show_curve` | `true` | Show the cumulative damage chart |
| `dps_curve_width` | `270.0` | Panel width, 720p reference |
| `dps_curve_height` | `55.0` | Chart height, 720p reference |
| `dps_curve_fill` | `true` | Fill below the chart |
| `dps_show_percent_bar` | `true` | Show percentage bars |
| `dps_show_weapon` | `true` | Show weapon icons |

### Development notes

Memory offsets, hook flow, the failed Palico-type investigation, NRO relocation checks, and the raw diagnostic log are in [research/](research/README.md), for maintainers and anyone building similar Forge plugins.

### License

Plugin code is MIT licensed, see `LICENSE`. The bundled Noto Sans SC font is licensed under SIL OFL 1.1, see `OFL.txt`.
