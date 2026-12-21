# APEX 27

A free SimHub dashboard for a dedicated 16:9 fourth monitor. The 1920 × 1080 layout brings together lap timing, nearby traffic, a track map, fuel information and pedal history. Race, practice and qualifying views adapt to the session and available telemetry. Choose a companion layout for existing wheel or external displays, or Full with driving instruments on screen.

[Download](https://github.com/Lord-of-the-Bots/apex27/releases/latest) · [Installation](INSTALL.md) · [Report a bug or suggest a change](https://github.com/Lord-of-the-Bots/apex27/issues)

**Version 1.2.1** extends the traffic and timing views to more SimHub data sources. The dashboard keeps the dedicated iRacing calculations and uses the existing APEX 27 bridge. If a game supplies lap timing without an opponent list, the timing panel takes the place of the driver table.

The race view highlights **LAST** in amber when it detects an invalid lap and the time matches the last completed lap. The driver table keeps status labels for leaders, class rivals and lap differences. Long gaps scale to fit the selected row size.

The previews show the SimHub interface with demonstration data.

![APEX 27](assets/standard-race.png)

## Two variants

| Variant | Purpose |
| --- | --- |
| **APEX 27** | For rigs with RPM, gear and flag indicators on the wheel or external displays. A large track map, wide pedal graphs and compact fuel panel use the space; RPM, gear and the general flag panel are omitted in every session mode. |
| **APEX 27 Full** | For rigs that need driving instruments on screen. Includes an analogue tachometer, speed, gear and top-row flags alongside lap timing, traffic, a track map, fuel and pedal history. |

Both variants retain automatic session views, lap prediction, the field ribbon, ratings and individual opponent flags where telemetry allows. Both include all 13 languages. They install separately and keep separate settings. Importing an update replaces the matching dashboard.

## Features

- **Full driving instruments:** an analogue tachometer, speed and gear in the upper-right panel, with general flags in the top row. Both variants support pit speed information when available.
- **Lap timing** shows the current, previous and predicted laps, the reference for the delta and separate personal and session bests. In iRacing the lap clock holds when simulation time stops and hides outside the car or during tow. Completed iRacing session records survive brief telemetry interruptions. Clean records require a continuously observed lap with no detected incident or invalidation.
- **Practice and qualifying:** a large current lap with prediction and live delta below, alongside the three best-lap records. Sector deltas compare each sector with its independent best in the current session.
- **Multiclass traffic:** the closest rivals ahead and behind in your class occupy fixed table rows, with nearby track traffic and your car between them. Each row has one gap field: race gaps for fixed class rivals and track intervals for nearby traffic. Choose eleven compact rows, seven rows or five rows with larger text. Practice and warmup can show the driver table or the detailed timing view.
- **Field overview:** a bottom ribbon shows cars around the lap when opponent track positions are available. Numbered circles sit at their actual track coordinates on a single rail. Opponents are drawn from last to first place; your larger blue circle is drawn on top. Pit circles are amber. The table includes each driver's last completed lap and individual flags when supplied by the game.
- **iRacing information:** participant iRating, licence/SR, field size and mean iRating for the session and your class. Includes an approximate ΔiR for the current class finishing order when the session status and participant ratings allow it. Eligibility follows the official/unofficial flags supplied by iRacing; the dashboard does not independently determine the minimum field size of each series.
- **Track map:** the map beside the table uses SimHub's track geometry and stays visible in the pits. Tyre information or lap progress can take its place when a map is unavailable.
- **Fuel and pedals:** fuel information and an 800-pixel-wide pedal panel in circuit views, using the original 4thMonitor graph with 400 points per channel, plus an ABS activity indicator. The lower-right panel can also show car and tyre information.
- **Display settings:** manual or automatic language selection, standard or dim palette, table text size and lower-right panel choice.
- **Session clock:** larger, bold local time in the lower-left corner, with the current session phase and its remaining time shown separately beside it.

![APEX 27 standard practice view](assets/standard-practice.png)

## Games and telemetry

**iRacing** uses the bridge's live telemetry and has its own rules for the grid, tow, live positions, finish and clean personal records. **Other simulators** use SimHub's timing and classification data. The dashboard reads one field snapshot for the table and ribbon. It checks the driver's identity before refreshing a gap. When the leaderboard changes and a driver can no longer be identified, the interval stays blank until the row refreshes.

Outside iRacing, the delta label identifies the available reference. An all-time best may come from SimHub's history. The session best includes completed laps with mistakes. The observed clean time requires a full lap with a supplied time and continuous validity information. Missing validity data leaves that record blank.

Panels use the information received by SimHub; the included bridge also reads the local iRacing telemetry feed directly for current race data. Missing times and deltas are shown as a dash. Fuel estimates require usable consumption data. Track maps require geometry saved, loaded or generated by SimHub from telemetry; a missing map does not necessarily indicate a dashboard problem.

Sector references are the independent fastest valid sectors of the current session. Live comparison uses a matching trace recorded while the dashboard is open; **≈** marks interpolation between telemetry samples. The first sector starts at lap time zero. Until a matching valid-lap trace is available, live sector delta shows a dash and a recording notice. Missing sector telemetry does not prevent available lap times from being shown.

In multiclass races, other classes are dimmed. A car one lap ahead appears in red with `+1 lap`. A car one lap behind appears in blue with `−1 lap`. In iRacing, lap colours after the finish use results or recorded finish crossings. Fixed class rivals use race gaps, including whole-lap differences such as `1L`. Nearby traffic uses track intervals. Mean iRating includes all eligible roster entries, including cars in the pits or no longer on track, and is hidden when ratings are incomplete.

Individual iRacing flags appear only when the corresponding telemetry is available. A yellow flag is a warning for a participant or their area, not an identification of a crashed car. A session-wide flag is not copied to every participant.

### Game-specific telemetry

- **Assetto Corsa Competizione** uses Broadcast live positions during a race when every car can be matched and positions are unique. Incomplete data, replays and finish screens use SimHub classification.
- **Automobilista 2** can use the UDP session state to identify a race when the session name is missing.
- **RaceRoom, Le Mans Ultimate and rFactor 2** show available penalties and pit information above the lap records. RaceRoom and LMU can display virtual energy (VE) beside the fuel heading. The fuel panel shows the margin once and indicates that it covers physical fuel only.
- **F1** treats teams as competitors in a single field. Full can display safety car and virtual safety car signals.
- **Gran Turismo 7** shows position and field size in the top row when supplied. These values alone do not identify opponents or the session type.
- **F1 2017** lists neighbouring race positions and omits physical track intervals.
- **Forza** shows fuel as a tank percentage and omits refuelling volume and per-lap consumption.
- **Assetto Corsa EVO** can display a map when the adapter enables it. A map can be available even without a driver table.
- **Rally** panels follow the available stage telemetry. Full includes RPM, speed and gear. Both variants retain pedal history.

Previews labelled **SimHub / Demo track** use SimHub's built-in demonstration map.

![APEX 27 Full race view with RPM, speed, gear and top-row flags](assets/full-race.png)

## Languages

English, Russian, German, Spanish, French, Italian, Brazilian Portuguese, Polish, Czech, Turkish, Japanese, Korean and Simplified Chinese.

Choose a language in **Language**. Manual selection always takes priority. **Auto — SimHub** follows SimHub's interface language and falls back to English if it is unsupported.

## Required APEX 27 plugin

`Apex27Plugin.dll` is the dashboard's companion plugin. It reads live iRacing telemetry, supplies the map component and its current position labels, saves observed clean lap records per car and track, and provides SimHub's language for automatic language selection. It reads simulator data without sending driving or pit commands.

The plugin is required for both dashboard variants, including when you choose a language manually or use another game. It was previously named `Apex27LanguagePlugin.dll`; the new name reflects its wider role.

## Installation

Requires **SimHub 9.13.3 or newer** on Windows and the included `Apex27Plugin.dll`.

Download and extract the **APEX27 ZIP** from the latest release. It contains both dashboards, the required plugin and installation instructions.

Version **1.2.1** uses **Apex27Plugin.dll 1.1.14.0**. If the DLL is already installed, import the updated dashboard and restart SimHub.

For a first installation or an upgrade from before 1.1.14, close SimHub, remove the old `Apex27LanguagePlugin.dll` if present, then copy `plugins/Apex27Plugin.dll` beside `SimHubWPF.exe`. Do not keep both plugins installed. Restart SimHub and enable **APEX 27 bridge**, then import either file from `dashboards`. Open the updated dashboard on your 16:9 display. See [INSTALL.md](INSTALL.md) for details.

## Feedback

[Report technical issues on GitHub](https://github.com/Lord-of-the-Bots/apex27/issues) so they can be investigated and fixed. Include the game, SimHub version, dashboard variant and steps to reproduce; a screenshot is helpful where relevant.

Suggestions for the displayed information, layout and element sizes are welcome on GitHub, Reddit or in the comments.

## Build

Build the required plugin with `src/plugin/build.ps1 -SimHubDir "C:\Program Files (x86)\SimHub"` in PowerShell, then run `python src/build.py --release`. This creates both dashboard files, the plugin, instructions and previews under `releases`, plus the versioned ZIP for publication. To rebuild only the dashboard files, run `python src/build.py`.

## Support

You can support the project with a crypto donation:

BTC (Bitcoin):
1NbtPNkofnKZRjLpULRjhKuAtbh12DovC9

USDT, TRX (TRC20):
TUgM6hPokF1vPUW8CRp77CgvF3YroabwFP

TON:
UQBLdOWJeVeVg4b0-HkQGNVV8HG6-xWS7moZOUfNBz2-Jf3u

ETH (ERC20):
0x14bba7b8b76ea4743a202bdee2144e4d558ddf93

LTC (Litecoin):
LRRS5YBeqfkYpw2jC2bDAWgpcgm7Wpu6pM
