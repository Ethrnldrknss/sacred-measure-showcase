# Sacred Measure

**Sacred Measure is a story-based card battler with exploration action-combat zones, in the vein of the legendary GBA and RPG titles of the mid-90s.** Right now the team is linking systems together and producing story-mode art, animations and game-system flow, aiming for a properly balanced experience that feels like a unique power fantasy.

You play the Wanderer, a lone swordsman in the Fringe, an untamed frontier. He walks the wilds in real time, and when a fight starts he wields the power of Fate through a deck of cards. The game runs in the browser on desktop and phone.

> **This is a showcase repository.** The game's source code is private. This repo holds screenshots, short clips, notes and a dev diary so you can see what we're building and how. All art and media are © the Sacred Measure team, all rights reserved (see [NOTICE.md](NOTICE.md)).

**Play it**
- Live build: **https://sabersaga.vercel.app**
- Playtest build (newest work, tester tools on): **https://sabersagax.vercel.app**
- The exploration zone (work in progress): https://sabersagax.vercel.app/?tile=c&tileart=1

Status labels used below:
- **Playable now**: in a public build today.
- **In progress**: partly built or greybox, playable on the playtest build only.
- **Planned**: designed, but not built yet.

---

## The Care-Takers' Hall (main hub) · Playable now (playtest build)

![The Care-Takers' Hall](media/hub_care_takers_hall.gif)

The Care-Takers' Hall is the game's home base. It's a rune-lit hall cut into a mountain, with a star altar at its centre and a keeper who turns to greet you as you pass. Outside is a cliff shelf with a starship pad, speeder pads and a holo-table that opens the sector map. The weather on the shelf changes at random: sun and wind, overcast, rain, storms (with wet-stone aftermaths) and dry heat. The Care-Taker Trials menu also lives at the altar, rebuilt around a blade whose runes light up as you clear each trial.

- Clip: [media/hub_care_takers_hall.mp4](media/hub_care_takers_hall.mp4) (17 s)
- Stills: [hub](media/hub_care_takers_hall.jpg) · [walking the Hall](media/hub_hall_walk.jpg)

## Exploration zones · In progress

![Exploration zone, Tile C (work in progress)](media/exploration_tile_c_wip.gif)

*Work in progress: tester readouts, debug markers and greybox shapes are visible in these captures.*

The Fringe is built as hand-painted, top-down tiles that you explore in real time. You can walk, run, sprint and dodge-roll, and the controls work with keyboard, controller or touch. The first tile ("Tile C") has these pieces built:
- a narrow grass canyon
- a raised high road joining the cliff shelves
- ramps, hop-offs and floor dips
- a blighted tree sitting in a shallow bowl on a plateau

The painted art and the greybox layout are both visible in the playtest build.

- Clips: [painted pass](media/exploration_tile_c_wip.mp4) · [high road walk](media/exploration_high_road_wip.mp4)
- Stills: [painted](media/exploration_painted_wip.jpg) · [greybox with event #1 markers](media/exploration_greybox_event1_wip.jpg)

## Random events, and how they feed the card battles

![Tall grass to card battle](media/grass_encounter_to_card_battle.gif)

The zones and the card battler share one character. What happens in the field carries into the fight and back again:

| Feature | Status | How it works |
|---|---|---|
| Tall-grass encounters | **Playable now** (playtest, Tile C) | Tall grass can start a hidden card battle. The tutorial canyon always gives you your first Dusk Wolf fight, so you learn what grass means. After you win it, every stretch of grass you cross has a small chance of an encounter, with a cooldown so fights don't stack. |
| Battle transition | **Playable now** (playtest) | A "!" pop and a stagger, then the screen shatters into the card battle. The battle music starts at the "!" and carries straight through. |
| Ability-set field enemies | **Playable now** (playtest) | Wild enemies fight with a small set of abilities instead of a full deck, and their resources are hidden. The Dusk Wolf bites, swipes, howls itself into a fury, circles to shield, and snarls to make you vulnerable. |
| Shared health | **Playable now** (playtest) | Damage you take in the field comes into the card battle, and the battle's result goes back out. |
| After-fight report | **Playable now** (playtest) | XP goes toward your Survival level, and there are random drops: a 15% chance of a tier-1 card and a 5% chance of a totem. Win and you return to the exact spot. Lose and you wake at the last safe area with full health. |
| Random weather | **Playable now** (playtest, hub shelf) | Weather states roll at random and blend into one another over time. |
| World event #1: the blighted tree | **In progress** (greybox) | A blighted tree's roots block the road and one ramp. Clearing the event withers the roots and opens the way. The clear is wired as a stub, and the withered-root art swaps in after it. The tree spawning enemies until it's destroyed is designed but not built yet. |
| Movement changes encounter odds | **Planned** | Sprinting through rustling grass raises the chance of an encounter, and a quick dodge-roll lowers it. |
| More random encounters | **Planned** | Sleeping wolves on high ground that leap down into the grass. Elite versions of enemies with an extra ability and scripted combos. Later grass enemies: shadow spearmen, their captain, and bigger beasts such as the Shadow Batlord. Some enemy moves will drop as cards you can keep. |

## The card battle · Playable now

![Card battle](media/card_battle.jpg)

Each turn you spend **Energy** to play cards from your hand. **Focus** powers the special moves, and **Barrier** soaks up hits. A **Rising Ire** meter builds as the fight goes on. **Flow Stance** swaps in a second hand for a one-turn burst, but you can't use it two turns in a row. Cards rank up when you earn duplicates, and you can kit the hero with passives, totems and star crystals. Enemies telegraph their moves, and bosses add phases and set-piece attacks.

- [Card face inspect](media/card_face_inspect.jpg) · [Hand loadout](media/card_hand_loadout.jpg) · [Main menu](media/main_menu.jpg) · [After-fight report](media/after_fight_report.jpg)

## PvP: the Ion City Arena

![Ion City Arena modes](media/arena_modes.jpg)

The Arena is a neon stadium in Ion City. Every fighter brings a fixed 5-card hand, and the fights never touch your saga save. You unlock fighters by beating them five times in the saga, or by buying them with arena tokens.

| Mode | Status | Notes |
|---|---|---|
| **Couch PvP** (local) | **Playable now** (live and playtest) | Two players, one screen. Pass the device between turns. [Fighter select](media/arena_couch_pvp_select.jpg) |
| **Online multiplayer** | **Beta** (live and playtest) | You host or join a room for a single battle against a friend, and online tournament rooms are in too. It's peer-to-peer (WebRTC) with a light matchmaking endpoint, and it has reconnect, resync and forfeit handling. There's no relay server yet, so players behind some strict networks may not connect, and rooms can sometimes drop. We haven't run a full cross-network test from our build machine. |
| **Bot fights** | **Playable now** | Easy, Normal or Hard. |
| **Tournament** | **Playable now** (offline brackets) / Beta (online rooms) | Quarterfinal to final, with token payouts that scale with difficulty. |
| **Offline Ladder** | **Playable now** (playtest) | Four tiers. The Intermediate and Expert bosses are still marked "coming soon" in the game. [Ladder](media/arena_offline_ladder.jpg) |
| **Ranks, tokens and shop** | **Playable now** | You earn arena XP and Silver and Gold tokens, and spend them on new fighters. |

![Ion City Arena battle](media/arena_ion_city_battle.jpg)

## Roguelite mechanics

| Mechanic | Status | How it works |
|---|---|---|
| **Mirror of Fates runs** | **Playable now** | A 15-stage run across five Mirror Halls. Your health carries from stage to stage, and each stage draws a foe for you. After a win the game previews your next opponent. You can suspend a run and come back, or abandon it. Runs earn Mirror Shards, a currency for the Mirror Shard shop, and some totems help across runs. |
| **Arena Offline Ladder** | **Playable now** (playtest) | Each tier is random fights plus a guaranteed boss. If you lose, the tier run starts over with a fresh draw. [Run over screen](media/arena_ladder_run_over.jpg) |
| **Fringe Survival arena** | **In progress** (playtest) | A wave-based action-combat arena where the run ends when you fall. The XP builds a Survival level from 1 to 100 that scales your damage, speed, crit chance and health. |
| **Persistent growth** | **Playable now** | Card duplicates rank cards up, and you also keep totems, star crystals and permanent bonuses. A New Game wipes everything for a true fresh start. |

## Game variations and modes

| Mode | Status | Notes |
|---|---|---|
| **Saga** (story) | **Playable now** | Chapter 1, "Welcome to the Fringe". A sector map of story fights, with Light and Dark path choices. |
| **Care-Taker Trials** | **Playable now** | Training trials at the Hall's altar, with reward picks. |
| **Mirror of Fates** | **Playable now** | The run mode described above. It unlocks through play. |
| **Fringe Gates** (Astral, Schism, Hollow) | **Playable now** | 15-node webs of fights, each gate with its own rewards, shop or library. They unlock later in the saga. |
| **Ion City Arena** | **Playable now** / Beta online | Couch, bots, ladder, tournaments and online. |
| **Exploration zones and the Survival arena** | **In progress** | The action-combat side of the Fringe. |
| **Offline play** | **Playable now** | Installs like an app. After one online visit, the playtest build caches itself and runs with the network off. |

## Art gallery

| | |
|---|---|
| ![Wanderer portrait](gallery/wanderer_portrait.jpg) | ![Wanderer from behind](gallery/wanderer_back.jpg) |
| The Wanderer (dev-diary host plate) | The Wanderer |
| ![Dusk Wolf](gallery/dusk_wolf_card_battle.jpg) | ![Ion City Arena stage](gallery/ion_city_arena_stage.jpg) |
| The Dusk Wolf card-battle sprite: idle, howl, pounce and leap | The Ion City Arena stage plate |
| ![Tile C overview](gallery/tile_c_overview_painted.jpg) | ![Blighted tree bowl states](gallery/shadow_tree_bowl_states.jpg) |
| A painted pass on Tile C's cliff shelves (work in progress) | The tree bowl: blighted, withered and purified (work in progress) |
| ![Shadow Batlord](gallery/shadow_batlord_hit.gif) | ![Shadow Batlord slam key poses](gallery/shadow_batlord_slam_keyposes.jpg) |
| The Shadow Batlord, a field boss (in progress) | Batlord slam key poses (in progress) |

## Dev diary

[**Developer Diary, build 01897**](media/dev_diary_01897.mp4) (1:57): the cliff shelf, the Care-Takers' Hall and its keeper, random weather, and the rebuilt trials blade.

## How it's made

I direct the game and make every call. The work is done by a small crew of Grok Bot agents, each with a job:
- **Programmer:** builds and tests the game.
- **Artist:** paints characters, sprites, tiles and card art.
- **Loremaster:** keeps the world consistent.
- **Press:** writes updates.
- **Warmaster:** plays the fights and reports what feels off.

Grok also generates and revises the painted art, writes code, drives a headless browser to test builds, and cuts dev-diary videos from real gameplay.

```mermaid
flowchart LR
    J([Joe directs]) --> P[Programmer bot<br/>builds and tests]
    J --> A[Artist bot<br/>paints art and animation]
    J --> L[Loremaster bot<br/>keeps the world]
    J --> R[Press bot<br/>writes updates]
    A --> P
    L --> A
    P --> X[Playtest build on Vercel<br/>sabersagax, tester tools on]
    X --> W[Warmaster bot<br/>playtests combat]
    X --> JP([Joe plays])
    W --> J
    JP --> J
    J -- feedback --> P
    J -- "approves" --> LIVE[Live build<br/>sabersaga]
    X -. "untouched until Joe says yes" .-> LIVE
```

The loop: I describe what I want, the crew builds it, and a playtest build goes up on Vercel. I play it, say what's wrong, and the next build goes up. The live build stays untouched until I approve.

## About this repo

- The game source is private. This repo is a showcase: media and notes only, with no game code.
- Captures labeled *work in progress* come from the playtest build and may show tester overlays or greybox.
- Art and media: all rights reserved. See [NOTICE.md](NOTICE.md).
