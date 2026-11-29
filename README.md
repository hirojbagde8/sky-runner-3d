# Sky Runner 3D

An endless 3D platformer for Android. Every stage is generated from its stage number, so there's always another one, and each gets longer and harder than the last.

![icon](icon-512.png)

## Download

**[⬇ Download the latest APK](../../releases/latest/download/SkyRunner3D.apk)**

Open the file on your Android phone and tap **Install**. If your phone asks, allow "Install unknown apps" for your browser or file manager.

## How to play

| Action | Touch | Keyboard |
|---|---|---|
| Run | ◀ ▶ buttons (bottom-left) | ← → / A D |
| Jump (hold for higher) | ▲ button (bottom-right) | Space / ↑ / W |
| Pause | ❚❚ (top-right) or Back button | Esc / P |

- Jump on enemies to defeat them. Chain stomps for combo points.
- Hit ◆ blocks from below to get coins and **power gems**. A power gem makes you big, so you can take one extra hit and smash bricks.
- Collect 100 coins for an extra life.
- Reach the flag (jump high on it for a bigger bonus), then walk into the portal.
- A checkpoint halfway through each stage saves your progress.
- Your furthest stage and best score are saved, so **Continue** picks up where you left off.

## Worlds, hazards & music

- **Long stages** that keep growing: about 300 tiles at stage 1, up to 900 tiles later on. Each stage has **two checkpoints** and a progress bar.
- **Six worlds** in rotation: Green Hills, Sunny Desert, Frozen Peaks, Lava Caverns, Candy Land and Starry Night. Each has animated water or lava, weather particles (snow, embers, leaves, fireflies) and a sun or moon.
- **The danger ramps up** stage by stage: crumbling floors (stage 3), hopping enemies (3), spinning fire bars (4), flying enemies (4), cannons (5), lava fireballs leaping from pits (6), slamming crushers (7) and saw blades (8). From stage 10, "gauntlet" sections combine several hazards.
- **A unique song for every stage.** Music is generated from the stage number, with its own key, scale, tempo, chord progression, melody, bass style, arpeggios and drum groove. Stage 7 always plays its own tune.

## How the build works

- The whole game is one self-contained WebGL file at `app/src/main/assets/www/index.html`. It has no libraries and works offline. You can also open it in a desktop browser to play.
- A small native Android app (`MainActivity.java`) shows it full-screen in landscape.
- Every push to `main` runs **GitHub Actions** (`.github/workflows/build-apk.yml`). It builds the APK and attaches it to a new **Release**. You can also start a build by hand from the **Actions** tab ("Run workflow").

Each build is signed with that build machine's own debug key. If Android refuses to install a newer build over an old one, uninstall the old app first.
