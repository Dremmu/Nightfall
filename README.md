<p align="center">
  <img src="src/main/resources/assets/nightfall/textures/gui/title.png" width="384" alt="Nightfall">
</p>

<h1 align="center">Nightfall</h1>
<p align="center">
  Round-based Zombies for Minecraft Java Edition<br>
  <strong>1.21.4 · Fabric · Java 21 · Solo &amp; co-op</strong>
</p>

<p align="center">
  <a href="#the-three-maps">Maps</a> ·
  <a href="#game-modes">Modes</a> ·
  <a href="#installation">Installation</a>
</p>

## Why I made Nightfall

I'm Dremmy. I wanted to bring the part of Call of Duty Zombies I love most into Minecraft — fighting endless hordes with fun wonder weapons and traps, and finding ways to optimise your games for the highest possible round.

I wanted high rounds to be as competitive as regular zombies. You get **12 hours of play time** to see how far you can go. The game also tracks your round times and easter egg completions.

> **A note on development** — I came up with the ideas and designed the game. I used ChatGPT to write the code. Yes, this is a vibe-coded mod. If you find a bug, a broken route or a new favourite strategy, I'd love to [hear about it](https://github.com/Dremmu/Nightfall/issues).

## The three maps

### Cinder Relay

**Start here if you're learning the game.** A simple map, with four connected rooms. The map has multiple perks, two wonder weapons, 3 traps, and is small and fast paced.

**Wonder weapons** · Tempest Coil freezes a group in place for a second before the discharge. Hollow Star clears a crowd instantly.

### Bloomfall Vale

**My favorite map with unique traps and routes** This map I wanted to genuinely be a beautiful experience, and I think it really did a good job cooking this one. Map is less simple, with many turns, the traps are pretty fun on this one I think and very unique.

The Snaproot trap needs you to step on it. You have just over a second to get clear before the roots close. **Thornsong**, the Vale's only wonder weapon, takes a second to charge too. Listen for the rising notes as you round a corner.

### The Sundering

**The largest map, split between two realms.** Heaven and hell has collided, Venture between a beautiful heavenly area with rainbows, clouds and pretty scenery, and a dull lava-filled hell-like area, 4 very unique traps that I also think are fun. Try them out.

**Daybreak** throws a halo that returns to your new position. Sidestep after firing to sweep a second lane. **Hellknell** burns an X into the floor for three seconds, giving time to kill a horde and a few extra.

Each map has a permanent cosmetic reward. Complete Cinder Relay for **Eclipse**, Bloomfall Vale for **Moonpetal** or The Sundering for **Solstice**. Earn **Aurora** separately with 250 career kills per weapon.

## Game modes

| Mode | Start | Challenge |
| --- | ---: | --- |
| Survival | 1 | Classic progression with up to 24 active enemies and three solo Afterglow purchases. |
| First Room | 1 | Every paid door stays sealed. Afterglow moves into the starting area. |
| Hard | 1 | Faster zombies, larger waves, shorter breaks and two solo Afterglow purchases. |
| Impossible | 100 | Start with 2,000 points and face up to 300 active enemies. |
| Strat Tester | 99, 100, 150 or 200 | Choose open or closed doors. Practise with all perks, map-specific wonder weapons, Monkey Bombs and unlimited revives. No saves, records or unlocks. |

## What changes as you climb?

- **Every 4–5 rounds** fog rolls in for a ten-hound hunt. Two attack at a time. Clear the hunt for Max Ammo.
- **Round 50** turns all wall weapons purple. Standard Mystery Box weapons can roll purple earlier for 50% more damage.
- **Round 99 and every odd round after it** bring back the instant-kill rounds I loved in World at War and Black Ops. Plan your ammo around the even rounds.
- **At any round**, three unshielded horde hits from full health down you, or five with Ironhide. Seven custom perk machines, wall buys, Overcharge and a roaming Mystery Box give you ways to adapt.

Open **Pause → Run statistics** to compare ten-round splits, accuracy, downs, box rolls and quest times. The HUD shows your round timer, total time and a session ID that survives a save and quit. The ID is to help with verification of high round competitive games, along with full footage. I'm not sure how many people will compete but I would love to set up a leaderboard for records.

## Installation

Nightfall includes custom zombie sounds, skin variants, weapon textures and animated camos. No extra resource packs are needed.

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for **Minecraft Java 1.21.4** using Java 21.
2. Download [Fabric API for 1.21.4](https://modrinth.com/mod/fabric-api/version/p96k10UR). Download current build from releases, or build Nightfall from this repository using the instructions below.
3. Place the Fabric API JAR and `Nightfall-2.2.1+1.21.4.jar` in your Minecraft profile's `mods` folder. Remove older Nightfall JARs first.
4. Launch Fabric, select **New game**, choose a map and mode, then press **Start game**. The map loads automatically. Use **Minecraft menu** to play a regular world.

<details>
<summary><strong>Build Nightfall from source</strong></summary>

Install Git, Java 21 and Python 3.10 or newer. The first build downloads pinned dependencies and checks their hashes. The art and audio are already included.

```sh
git clone https://github.com/Dremmu/Nightfall.git
cd Nightfall
python build.py
```

Find the installable JAR in `build/`. Use `python3` if that's your Python command. Run `python build.py --test` for the model checks and Fabric server gameplay tests.

</details>

### First run

| Default control | Action |
| --- | --- |
| Right click | Fire or throw the selected item |
| G | Buy, interact, claim a box reward or revive a teammate |
| R | Reload |
| 1–3 | Select a weapon. Mule Kick unlocks slot 3. |
| 4 / 5 | Select Monkey Bombs / grenades |
| Esc | View stats, choose camos or save a solo run |

Rebind **Use / interact** and **Reload** under Options → Controls → Key Binds → Nightfall. 

**Solo** · Pausing stops both clocks. Resume one saved run per map from the Nightfall menu. Starting a fresh run on that map replaces its checkpoint after confirmation.

**Co-op** · Install the same versions on the server and each client. Choose **Play co-op** for LAN or a server. From the Overworld, use `/nightfall join`, `/nightfall vale` or `/nightfall sundering` to start a map. Once a game is active, use `/nightfall join` to enter it and `/nightfall leave` to return with your gear. Each wonder weapon can have only one owner at a time. You have 30 seconds to revive a downed teammate before they spectate until the next round.

---

Nightfall is an independent fan project by [Dremmy](https://github.com/Dremmu). It is unaffiliated with Mojang, Microsoft and Activision.
