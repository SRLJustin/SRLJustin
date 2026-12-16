<div align="center">

# Justin

Network, systems and software engineer · developer at RoeLite · script writer at TeeMob

[![Follow](https://img.shields.io/github/followers/SRLJustin?label=Follow&style=for-the-badge&logo=github&logoColor=white&color=ea4aaa&labelColor=24292f)](https://github.com/SRLJustin)
![Profile Views](https://komarev.com/ghpvc/?username=SRLJustin&color=24292f&style=for-the-badge)

---

### [RoeLite](https://roelite.net)

<img src="assets/roelite.webp" width="80" alt="RoeLite">

Core developer since 2023

Desktop client, plugin platform and tooling for Old School RuneScape and private servers

`5K+ commits` · `14 repos` · `plugins, server and tooling`

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-2B2E3A?style=flat-square&logo=electron&logoColor=9FEAF9)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)

**Plugins and API:** shared plugin API across OSRS and the private-server builds
<br>
**World Walker:** pathfinding across the whole map, with doors, stiles, tolls, transports and members gates
<br>
**AI workflows:** Claude Code skills that drive plugin, game-update and server work

---

### [TeeMob](https://teemob.net)

<img src="https://teemob.net/apple-touch-icon.png" width="80" alt="TeeMob">

I develop `10 scripts` for Old School RuneScape, from a character's first steps on Tutorial Island to solo raids.

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

#### srlAutoMax

Set the goals for each character and AutoMax picks what to do next across free-to-play and members worlds.

`20+ quests completed in live tests` · `Main, Ironman and Hardcore Ironman`

**Quest planning** · Pick Animal Magnetism and AutoMax can work through prerequisite quests first. If the character still needs Crafting, it trains to the required level, then returns to the activity schedule.

**Activity balance** · Early accounts spend more time questing. As total level rises, the default schedule shifts towards Slayer and bosses. You can also set your own mix or share a goal profile between characters.

**Ironman supplies** · In live tests of Doric's Quest, AutoMax bought clay on the Grand Exchange for a main. On an Ironman, it mined the clay and ore south-west of Varrock.

#### More TeeMob scripts

<table>
<tr>
<td align="center" width="33%"><img src="assets/teemob-accountbuilder.png" width="64" alt=""><br><b>srlAccountBuilder</b><br><sub>Build an ordered list of up to 100 F2P training and quest tasks</sub></td>
<td align="center" width="33%"><img src="assets/teemob-tutorialisland.png" width="64" alt=""><br><b>Tutorial Island</b><br><sub>Resume at any stage and reach Lumbridge as a main, Ironman, Hardcore or Ultimate</sub></td>
<td align="center" width="33%"><img src="assets/teemob-powerskiller.png" width="64" alt=""><br><b>PowerSkiller</b><br><sub>Train Woodcutting, Mining or Fishing in place and drop the haul</sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="assets/teemob-tombsofamascut.png" width="64" alt=""><br><b>Tombs of Amascut</b><br><sub>Plan solo raids with custom path order, invocations and supply choices</sub></td>
<td align="center" width="33%"><img src="assets/teemob-phosanisnightmare.png" width="64" alt=""><br><b>Phosani's Nightmare</b><br><sub>Switch from crush gear to magic for the totems and restock between trips</sub></td>
<td align="center" width="33%"><img src="assets/teemob-fightcaves.png" width="64" alt=""><br><b>Fight Caves</b><br><sub>Use ranged safespots and repeat runs up to a fire cape target</sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="assets/teemob-scurrius.png" width="64" alt=""><br><b>Scurrius</b><br><sub>Fight in a private instance with melee, ranged or magic</sub></td>
<td align="center" width="33%"><img src="assets/teemob-doomofmokhaiotl.png" width="64" alt=""><br><b>Doom of Mokhaiotl</b><br><sub>Claim loot at a chosen depth, on a unique drop or when supplies run low</sub></td>
<td align="center" width="33%"><img src="assets/teemob-masteringmixology.png" width="64" alt=""><br><b>Mastering Mixology</b><br><sub>Train Herblore, unlock Varlamore and play the minigame on Aldarin</sub></td>
</tr>
</table>

---

### Atlas Forge

<img src="assets/atlas-forge.png" width="80" alt="Atlas Forge">

I built Atlas Forge to investigate bugs across my TeeMob scripts, ship fixes and verify them in-game.

`Self-hosted` · `Parallel agents` · `Automatic failover`

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Investigation** · Forge matches Discord uploads to incident reports by script build and game tick. Agents use replays to check how the game responded to each action.
<br>
**Parallel fixes** · Codex or Claude Code agents work on independent srlAutoMax bugs in isolated checkouts. Separate agents review and test patches before Forge combines them for a final check.
<br>
**Follow-up** · Forge revisits blocked reports when the SDK changes and reopens bugs that return in later runs.

I can watch each investigation in a live console and step in when an agent needs a decision. Once a fix syncs to TeeMob, Forge posts an update to Discord for players.

**Fight Arena · Three clicks, zero entries**
<br>
The script clicked the door three times. The guard turned the player away every time.
<br>
An automatic gear change had removed the disguise. Forge verified the fix when a later run showed the player **inside the arena**.

---

### [OpenOSRS](https://github.com/open-osrs)

<img src="https://github.com/open-osrs.png" width="80" alt="OpenOSRS">

Org member and maintainer, 2019 to 2022

Open-source Old School RuneScape client built on RuneLite

`74 merged PRs` · `170+ commits` · `#18 contributor to the client`

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Mixins](https://img.shields.io/badge/Mixins_%26_bytecode_injection-24292f?style=flat-square)

Merged upstream RuneLite into the client and kept it building
<br>
Ported the client to new game revisions (rev 205, rev 206)
<br>
Mixins and API: object heights, clan members, click boxes kept for older plugins
<br>
Kept third-party plugins working through config and API changes
<br>
Client fixes: macOS quit crash, sound export, sprite mapping
<br>
Plugin work: world hopper region filters, bank search hotkey, HD HP bars

---

### NightJar

<img src="assets/nightjar.svg" width="80" alt="NightJar">

Viewer for Swann / RaySharp NVRs with no vendor plugin and no Internet Explorer

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)

Reverse-engineered and documented the recorder's media protocol
<br>
Live view in full 4K and recordings, one camera or a synchronised grid
<br>
Zoomable day timeline with the NVR's own motion and person activity
<br>
Find people, vehicles, animals and pets, with watched zones
<br>
Clips, bookmarks, NVR health and settings
<br>
MCP server so an AI assistant can drive it

---

### [Beam](https://github.com/SRLJustin/Beam)

<img src="assets/beam.svg" width="80" alt="Beam">

Turns a Google TV or Android TV into a second Mac display over Wi-Fi, no cables or AirPlay

`~40 ms round trip` · `~55 fps` · `hardware video on both ends`

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Android TV](https://img.shields.io/badge/Android_TV-3DDC84?style=flat-square&logo=android&logoColor=white)

Adds a real extra display to macOS through the private CGVirtualDisplay API
<br>
Captures it with ScreenCaptureKit and encodes low-latency H.264 with VideoToolbox
<br>
TV app decodes straight to the screen with MediaCodec and acknowledges every frame, so lag can't build up
<br>
Finds the TV on the network by itself, extend or mirror, up to 4K HiDPI
<br>
TV app built with the plain Android SDK, no Gradle

---

### Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
<br>
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)

</div>
