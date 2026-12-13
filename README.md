# BlueSlots

简体中文 | [English](#english)

给《空洞骑士：丝之歌》（Hollow Knight: Silksong）的纹章（Crest）**额外添加工具槽位**，让默认纹章也能装备德鲁伊之眼 / 德鲁伊双瞳等蓝色工具。


## 功能

- 默认给**猎人纹章（Hunter，初始纹章）**和**漫游者纹章（Wanderer，骨墓左侧教堂）**各加 **2 个蓝色工具槽**；
- 新槽位默认解锁，可直接装备德鲁伊之眼 / 德鲁伊双瞳；
- 自动重算槽位间的方向导航，手柄 / 键盘可正常移动选中；
- **不修改存档**：仅在运行时补槽位，卸载 mod 即恢复原样；
- 纯反射实现，不直接引用 `Assembly-CSharp`，对游戏小版本更新更宽容；
- 全部参数可配置（数量、颜色、目标纹章、槽位坐标）。

## 环境要求

- 《Hollow Knight: Silksong》
- [BepInEx 5](https://github.com/BepInEx/BepInEx)（x64，装到游戏根目录）

## 安装

1. 安装 BepInEx 5 并启动一次游戏，生成 `BepInEx/` 目录；
2. 把 `DruidCrestSlots.dll` 放进 `BepInEx/plugins/`；
3. 启动游戏，进游戏后在长椅打开纹章界面查看。

## 配置

首次启动后生成 `BepInEx/config/YourName.DruidCrestSlots.cfg`（装了 Configuration Manager 可在游戏内按 F1 修改，改完需重启游戏生效）：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| 数量 | `2` | 给每个目标纹章额外增加几个槽位（1–6） |
| 槽位颜色 | `Blue` | 新增槽位颜色，可选 `Blue` / `Yellow` / `Red` / `Skill`；德鲁伊之眼/双瞳是蓝色工具，选 `Blue` |
| 目标纹章 | `Hunter,Wanderer` | 逗号分隔、按名字模糊匹配（可匹配 Hunter 的进化版本）；填 `ALL` 给全部纹章加 |
| 槽位X | `-4.5` | 新槽位 UI 横坐标（多个槽位依次向左排开） |
| 槽位Y | `-3.5` | 新槽位 UI 纵坐标 |

## 工作原理

通过 Harmony 补丁在 `ToolItemManager.Awake` 之后，向 `ToolItemManager.crestList` 中每个纹章的 `slots` 数组追加 `SlotInfo`，并按最近距离重算槽位的 `NavLeft/Right/Up/DownIndex` 导航索引。此做法与 Nexus 上的 [Extra Crest Tool Slots](https://www.nexusmods.com/hollowknightsilksong/mods/300)（作者 Truinto）思路一致；游戏本身对纹章槽位数量有兼容处理，因此不写入存档数据。

## 排查

看 `BepInEx/LogOutput.log` 中的这几行：

- `Druid Crest Slots 已加载：+2 个 Blue 槽，目标纹章 = Hunter,Wanderer` —— mod 已加载；
- `纹章 Hunter：已追加 2 个 Blue 槽位` —— 匹配到目标纹章（同时会列出每个纹章的实际内部名称，方便填写“目标纹章”）；
- `新槽位类型回读：…=Blue` —— 槽位颜色已实际写入。

若回读结果不是 `Blue`，或提示 `未找到 ToolItemManager`，说明游戏版本结构有变动，请附日志提 Issue。

## 从源码构建

- 目标框架：.NET Framework 4.6.2（net462），BepInEx 5 插件；
- 依赖引用：`BepInEx.dll`、`0Harmony.dll`（位于游戏 `BepInEx/core/`）、`UnityEngine.dll` 与 `UnityEngine.CoreModule.dll`（位于 `Silksong_Data/Managed/`，也可用 NuGet 包 [UnityEngine.Modules](https://www.nuget.org/packages/UnityEngine.Modules) 替代）；
- 把 `DruidCrestSlots.csproj` 中的 `HintPath` 改为你本机上述目录，然后：

```bash
dotnet build DruidCrestSlots.csproj -c Release
```

产物为 `bin/DruidCrestSlots.dll`。项目不引用 `Assembly-CSharp.dll`（全部运行时反射），所以构建不需要游戏本体 DLL。

## 致谢

- [Extra Crest Tool Slots](https://www.nexusmods.com/hollowknightsilksong/mods/300)（Truinto）—— 纹章补槽思路参考；
- [BepInEx](https://github.com/BepInEx/BepInEx) / [HarmonyX](https://github.com/BepInEx/HarmonyX)。

## 声明

- 非 Team Cherry 官方产品，与 Team Cherry / Hollow Knight 无关联；
- 本 mod 不修改存档，卸载后槽位恢复原样；仍建议在 mod 使用前备份存档；
- 许可证：MIT（可按需替换为你自己的许可证）。

---

# English

[简体中文](#简体中文--english) | English

Adds **extra tool slots** to Crests in *Hollow Knight: Silksong*, so the default Crest can also equip **Druid's Eye / Druid's Eyes** (blue tools).

> Note: vanilla Silksong slots only come in Red / Yellow / Blue / White (silk skills) — there are **no green slots** in the base game. Druid's Eye and Druid's Eyes are **blue tools**, so this mod adds blue slots that accept them.

## Features

- Adds **2 blue tool slots** to the **Hunter Crest (default)** and the **Wanderer Crest** (chapel on the left in Bonegrave);
- New slots are unlocked by default, ready for Druid's Eye / Druid's Eyes;
- Directional navigation between slots is recalculated, so gamepad / keyboard navigation keeps working;
- **Save data is untouched** — slots are added at runtime only; uninstall to restore;
- Pure reflection, no compile-time reference to `Assembly-CSharp`, tolerant to minor game patches;
- Fully configurable (count, color, target crests, slot position).

## Requirements

- *Hollow Knight: Silksong*
- [BepInEx 5](https://github.com/BepInEx/BepInEx) (x64, installed into the game root)

## Installation

1. Install BepInEx 5 and launch the game once so the `BepInEx/` folder is generated;
2. Drop `DruidCrestSlots.dll` into `BepInEx/plugins/`;
3. Launch the game and open the Crest menu at a bench.

## Configuration

`BepInEx/config/YourName.DruidCrestSlots.cfg` is generated on first launch (editable in-game via Configuration Manager, F1; restart the game after changes):

| Setting | Default | Description |
| --- | --- | --- |
| 数量 (Count) | `2` | Extra slots per target crest (1–6) |
| 槽位颜色 (Slot Color) | `Blue` | `Blue` / `Yellow` / `Red` / `Skill`. Druid's Eye/Eyes are blue tools, so use `Blue` |
| 目标纹章 (Target Crests) | `Hunter,Wanderer` | Comma-separated, fuzzy name match (covers Hunter upgrade variants); `ALL` applies to every crest |
| 槽位X (Slot X) | `-4.5` | UI X position of new slots (stacked leftwards) |
| 槽位Y (Slot Y) | `-3.5` | UI Y position of new slots |

## How It Works

A Harmony postfix runs after `ToolItemManager.Awake`, appends `SlotInfo` entries to each crest's `slots` array in `ToolItemManager.crestList`, and recomputes `NavLeft/Right/Up/DownIndex` by nearest distance. This follows the same approach as [Extra Crest Tool Slots](https://www.nexusmods.com/hollowknightsilksong/mods/300) by Truinto on Nexus; the game itself handles crests with different slot counts, so no save data is written.

## Troubleshooting

Check these lines in `BepInEx/LogOutput.log`:

- `Druid Crest Slots 已加载：+2 个 Blue 槽…` — mod loaded;
- `纹章 Hunter：已追加 2 个 Blue 槽位` — crest matched (the log also lists every crest's internal name, useful for the "target crests" setting);
- `新槽位类型回读：…=Blue` — slot color was actually applied.

If the readback is not `Blue`, or you see `未找到 ToolItemManager`, the game structure changed in your version — please attach the log in an Issue.

## Building from Source

- Target framework: .NET Framework 4.6.2 (net462), BepInEx 5 plugin;
- References: `BepInEx.dll` and `0Harmony.dll` (in the game's `BepInEx/core/`), `UnityEngine.dll` and `UnityEngine.CoreModule.dll` (in `Silksong_Data/Managed/`, or the [UnityEngine.Modules](https://www.nuget.org/packages/UnityEngine.Modules) NuGet package);
- Point the `HintPath`s in `DruidCrestSlots.csproj` to those folders, then:

```bash
dotnet build DruidCrestSlots.csproj -c Release
```

Output: `bin/DruidCrestSlots.dll`. The project never references `Assembly-CSharp.dll` (runtime reflection only), so the game binary is not needed to build.

## Credits

- [Extra Crest Tool Slots](https://www.nexusmods.com/hollowknightsilksong/mods/300) (Truinto) — crest slot approach reference;
- [BepInEx](https://github.com/BepInEx/BepInEx) / [HarmonyX](https://github.com/BepInEx/HarmonyX).

## Disclaimer

- Unofficial fan mod; not affiliated with Team Cherry or Hollow Knight;
- Does not modify save data; uninstalling restores original slots. Backing up saves before using any mod is still recommended;
- License: MIT (replace with your own if needed).

> 注：部分内容可能由AI生成
