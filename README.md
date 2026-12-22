<div align="center">

<br />

# 🚇 Kymlinge Station

### _A first-person horror game in the Stockholm metro_

<br />

![Three.js](https://img.shields.io/badge/Three.js-3D-0B2B1A?style=flat-square&logo=threedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-0B2B1A?style=flat-square&logo=javascript&logoColor=white)
![Web Audio](https://img.shields.io/badge/Web%20Audio-API-1F7A45?style=flat-square)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-Voices-1F7A45?style=flat-square&logo=elevenlabs&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-Deployed-0B2B1A?style=flat-square&logo=netlify&logoColor=white)

<br />

> You fall asleep on the last night train in Stockholm, the train crashes, and you wake up in
> Kymlinge, the metro station that never opened. Something walks the platforms, and
> **it only moves when you are not looking at it.**

<br />

🌐 **Play it here →** [kymlinge-station.netlify.app](https://kymlinge-station.netlify.app/)

<br />

🏆 _**1st place** at Make One Step: Game Hackathon No. 01, Stockholm, November 2026._

<br />

![Kymlinge Station poster](assets/kymlinge-station-poster.jpg)

<br />

</div>

---

## ✨ Features

- **🚆 Cinematic opening** — an empty night train, Stockholm through the windows, then a crash
- **👁️ Don’t look away** — the creature freezes while you look and moves when you look away or blink
- **😣 Eye strain** — your eyes get tired and force you to blink
- **🗺️ Maze of tunnels** — green nödutgång signs show the way out; shortcuts are faster but riskier
- **🗣️ The hero speaks** — voice lines and breathing get more frightened when it is close
- **❤️ Heartbeat** — always beating, and racing when the creature is near
- **🥐 Loot** — kanelbullar (+2), kardemummabullar (+5) and a golden Dalahäst (+50 and an extra sprint)
- **🌅 Two endings** — escape at sunrise, or go back in with an axe (+100)
- **🎚️ Easy and Medium** — high scores and ranks are saved in the browser

---

## 📸 Screenshots

| The night train                                                        | Waking up in Kymlinge                                                     |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| ![The night train before the crash](assets/screenshot-night-train.jpg) | ![The wrecked train and the Kymlinge sign](assets/screenshot-station.jpg) |

---

## 🧰 Tools & Tech Stack

| Layer        | Tools                                                |
| ------------ | ---------------------------------------------------- |
| **3D**       | Three.js with bloom and film grain                   |
| **Logic**    | JavaScript, no framework and no build step           |
| **Sound**    | Web Audio API: footsteps, echo, heartbeat, music mix |
| **Voice**    | ElevenLabs                                           |
| **Graphics** | HTML Canvas for signs, posters and textures          |
| **Models**   | GLTF, passengers from Microsoft Rocketbox (MIT)      |
| **Hosting**  | Netlify, previews in Lovable                         |

---

## 📁 Project Structure

```
hackathon-kymlinge-station/
├── netlify.toml               # Publishes kymlinge-station/
├── assets/                    # Poster and screenshots
└── kymlinge-station/          # The game
    ├── index.html             # Scenes, rules, sound and UI
    ├── game-blood-rules.js    # Blood pools and footprints
    ├── wraith*.glb            # The creature: idle, walk, run
    ├── audio/                 # Voice lines and breathing
    ├── graffiti/              # Graffiti and handprints
    ├── models/metro/          # Stockholm backdrop and passenger
    └── vendor/                # Three.js and other libraries
```

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/KausarShangareeva/hackathon-kymlinge-station.git
cd hackathon-kymlinge-station
```

**2. Start a local server**

```bash
npx http-server kymlinge-station
```

Open the address shown in the terminal. Best on a computer, with the sound on 🎧

Add `?demo` to the address to watch an autopilot play. More about the rules: [`kymlinge-station/README.md`](kymlinge-station/README.md)

---

## 🎮 Controls

| Key                    | Action                             |
| ---------------------- | ---------------------------------- |
| **W A S D** or arrows  | Move and turn                      |
| Drag the view          | Look around                        |
| **Space** (hold)       | Close your eyes                    |
| **Shift**              | Sprint for 3 seconds, once per run |
| **F**                  | Full screen                        |
| **Space** in the intro | Skip the train ride                |

---

## 🧠 How It Works

1. **Opening** — the night train is its own small 3D scene with a timed script
2. **Wake up** — the station maze is built for this run
3. **Line of sight** — every frame the game checks if you can see the creature; if not, it moves closer
4. **Blinking** — at 100 eye strain you must blink, and that is when it gets nearer
5. **Sound as a warning** — breathing, heartbeat and voice change with the distance
6. **Escape** — reach the exit, get your score, then leave or go back and fight

---

## 📝 What We Learned

- Building a full 3D game in the browser without build tools
- Making fear with rules: line of sight, blinking and eye strain
- Scripting a cinematic intro with camera, light and timed sound
- Working as a team in one repository: branches, merges and conflicts

---

## 🙏 Credits

- Stockholm night photo by John Samuel, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Passenger model from the [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) Avatar Library (MIT)
- Hero voice made with ElevenLabs

Full details: [`kymlinge-station/models/metro/CREDITS.md`](kymlinge-station/models/metro/CREDITS.md). Free to use for education; third-party assets keep their own licences.

---

<div align="center">

<br />

Don’t blink 👁️

</div>
