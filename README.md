<div align="center">
  <img src="icons/icon-512.png" alt="ANDUS game icon" width="108" />
  <h1>ANDUS</h1>
  <p><strong>Sixteen rooms. One monster. How long can you hide?</strong></p>
  <p>اندس — لعبة غميضة ورعب ثنائية الأبعاد</p>
  <p>Web &amp; PWA · Arabic &amp; English · Desktop &amp; Mobile</p>
  <p><a href="#how-to-play">How to play</a> · <a href="#game-modes">Game modes</a> · <a href="#getting-started">Getting started</a> · <a href="#العربية">العربية</a></p>
  <img src="docs/screenshots/welcome.png" alt="ANDUS main menu" width="880" />
</div>

## About

ANDUS is a top-down 2D horror game about hiding from a one-eyed creature. You are trapped in a house with sixteen furnished rooms. Find a hiding place before the countdown ends, listen to the monster's footsteps, and hope it walks past your door.

The house gets smaller as you progress. With fewer places to hide, every decision matters.

## How to play

1. Choose a mode and difficulty, then start a run.
2. Reach a room before the timer runs out. You can change your hiding place while there is time left.
3. Andus keeps his eye shut while you hide. When the hunt begins, he opens his eye and searches the house. If you are still in the corridor, he will attack you directly.
4. Survive to earn points and advance. Getting caught costs one life.
5. Bonus rooms award double points, but have a 30% higher selection weight than ordinary rooms.

### Controls

| Device / setting | Controls |
| --- | --- |
| **PC — Manual movement** | Move with the arrow keys. Stop at a door for one second, then press **E** to enter. |
| **PC — Select a room (default)** | Click a room and the character walks there automatically. |
| **Mobile / touch** | Tap a room to move there. |

Room selection is the default for new players. Choose your preferred PC control style in **Settings → PC controls**. The preference is saved automatically. Use the pause button to stop the gameplay clock and resume your run later in the same session.

<div align="center">
  <img src="docs/screenshots/game.png" alt="Furnished rooms and corridors in ANDUS" width="880" />
</div>

## Survival kit

Survive in a room containing an item to collect it automatically. Carry up to **three individual items**; duplicates are allowed. Each item takes one slot and is consumed when used. Use or discard items during the hiding phase.

| Item | Effect |
| --- | --- |
| Medkit | Restore one missing life, up to the difficulty maximum. |
| Alarm | Distract Andus into another room for the current round. |
| Key | Lock your current room for the current round. |

The alarm and key require you to reach a room before activation. Standing outside when the timer ends remains dangerous. Items are carried across levels within a run, and reset on a new run. Heartbeat audio becomes faster and louder as Andus approaches, accompanied by a red edge vignette that intensifies with proximity. Reduced-motion preferences are respected.

## Game modes

| Mode | Description |
| --- | --- |
| **Survival** | An endless challenge to achieve your highest score. |
| **Story** | An eight-level journey with an interactive finale. Discover the ending yourself. |

Each mode has its own personal high score.

## Difficulty and progression

| Difficulty | Lives | Successful rounds for the first level-up |
| --- | :---: | :---: |
| Calm | 3 | 6 |
| Balanced | 3 | 5 |
| Nightmare | 1 | 3 |

Lives are restored to the difficulty's maximum when you reach levels 4 and 8. Later upgrades require more successful rounds. In Survival, the game continues beyond level 8 with two rooms remaining.

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8+ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rooms | 16 | 14 | 12 | 10 | 8 | 6 | 4 | 2 |

## Make it yours

- Adjustable hiding countdown: 7–20 seconds.
- Two dark themes: **Shadow** and **Phantom**.
- Arabic and English interfaces.
- Animated player and monster, furnished rooms, footsteps and monster vocal effects.
- Pause and resume during gameplay.
- Shareable 1080 × 2160 PNG score cards.
- Responsive layout, including a compact mobile scoreboard.
- Local high scores and preferences; no account required.
- Installable PWA with offline support after a successful initial load.

<div align="center">
  <img src="docs/screenshots/mobile.png" alt="Mobile gameplay" width="280" />
  <img src="docs/screenshots/settings.png" alt="Settings including PC control selection" width="520" />
</div>

> **Audio notice:** ANDUS includes suspenseful sounds and sudden loud effects. Adjust your volume before playing.

## Getting started

Download or clone this repository and serve the project folder with any static web server. For example, with Python installed:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

To publish with GitHub Pages, open your repository's **Settings → Pages**, select **Deploy from a branch**, and choose the branch and root folder containing `index.html`. When the HTTPS site is available, you can install the game using a supported browser's install option. No build command or server-side application is required.

## Technology

HTML · CSS · Vanilla JavaScript · SVG · Canvas · Web Audio API · Local Storage · Service Worker

The game runs entirely in the browser. High scores and settings are stored locally. Clearing site data may remove your records.

## العربية

**اندس** لعبة رعب وغميضة ثنائية الأبعاد. تبدأ داخل منزل فيه 16 غرفة، وعليك الاختباء قبل انتهاء المؤقت. إذا بقيت في الممر، يهجم عليك آندُس مباشرة. كلما تقدمت بالمستويات تقل الغرف حتى تبقى غرفتان فقط.

- **السيرفايفل:** تحدٍّ بلا نهاية لجمع أعلى نقاط.
- **القصة:** تجربة من ثمانية مستويات بنهاية تفاعلية.
- **التحكم:** اختر بين الأسهم وزر E أو الضغط على الغرف من الإعدادات بالكمبيوتر. بالجوال اختر الغرفة باللمس.
- **الصعوبة:** الهادئ والمتوازن بثلاث حيوات، والكابوس بحياة واحدة، وتتجدد عند المستويين الرابع والثامن.
- **التخصيص:** ثيمان داكنان، لغتان، ومؤقت من 7 إلى 20 ثانية، مع تصدير صورة النتيجة.

---

<div align="center">
  <strong>ANDUS BY RAKAN ALZAHRANI</strong><br />
  تطوير ركان الزهراني
</div>
