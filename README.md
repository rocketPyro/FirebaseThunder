# Firebase Thunder

A Claude assisted remake of the old Apple II game, *Sabotage*.

You command a lone howitzer on a jungle firebase. Shoot down the helicopters, stop the paratroopers
before they land, and hold out through the bomber raids, with the women of the camp keeping your gun
in one piece.

## Download and play

Get Firebase Thunder from the [latest release](https://github.com/rocketPyro/FirebaseThunder/releases/latest).

### Windows

Windows 10 or 11, in one of two ways:

- **Installer (recommended):** download `FirebaseThunder-5.2-setup.exe`, run it, accept the license and
  play. It installs just for you, with no administrator password, and adds Firebase Thunder to the Start
  menu. Uninstall it from **Settings > Apps**.
- **Zip:** download `FirebaseThunder-5.2.zip`, unzip it into a folder of its own and run
  `FirebaseThunder.exe`.

The installer isn't signed yet, so Windows may show *"Windows protected your PC"* the first time you run it.
To go ahead, click **More info**, then **Run anyway**.

### Android

Android 7.0 or later, on a 64-bit phone or tablet (practically every phone from the last six years). The app
never asks you to approve any permissions. It isn't on Google Play yet, so you install the file yourself:

1. On your phone, download `FirebaseThunder-5.2-android.apk` and open it.
2. If Android asks, allow your browser or file manager to **install unknown apps**.
3. If **Play Protect** says it doesn't recognise the app, tap **More details**, then **Install anyway**.

It plays full screen in landscape, and vibrates when the gun is hit. Uninstall it like any other app.

## Controls

On Windows:

| Key | Action |
| --- | --- |
| Left / Right | Turn the cannon: a tap is a small step for fine aiming; hold to swing round, faster and faster |
| Mouse click | Aim the cannon at that spot in the sky |
| Space | Fire; hold to keep firing (watch the barrel heat) |
| P | Pause and carry on (the game also pauses when you switch to another window) |
| R | Restart |
| F11 | Full screen on and off |
| Esc | Exit |

On Android, with the on-screen buttons:

| Button | Action |
| --- | --- |
| ◄ / ► (bottom left) | Turn the cannon: tap for a small step, hold to swing round |
| A finger in the sky | Aim the cannon there; drag it to swing the gun round |
| FIRE (bottom right) | Fire; hold to keep firing |
| Pause (top right) | Pause and carry on |
| Back | Exit |

You can aim and fire at the same time with two fingers. After a game, tap **Play Again** to restart.

The game world is a fixed 1280x720 and is scaled to fit the window or screen, so it plays the same at any
size. On Windows the window can be resized; it looks best at 1920x1080.

## How it plays

**The helicopters.** Huey helicopters cross the sky at different heights and speeds. You hear them coming
before they fly into view. Shoot them down. They drop paratroopers, two or three from each helicopter,
one after another as it crosses: shoot it down first and the men still aboard go down with it. Hit a
parachute and the soldier falls to his death, or hit the soldier himself and he bursts into a pink mist.
Wrecks that fall onto other helicopters or parachutes bring those down too (chain kills). Quick kills in
a row build a **combo** that multiplies your points, up to x3.

**The soldiers.** If enough paratroopers land (7 with the default settings), they form a human pyramid
beside the cannon, one climbs up and plants dynamite, and the cannon is lost. Keep the landing count down.

**Firepower.** Points upgrade the shells (heavy at 2,500 points into each wave, explosive at 8,000), and each
upgrade also fires faster:

| Weapon | Effect | What it does to a helicopter |
| --- | --- | --- |
| Standard | Basic shell | Tips it over and it falls |
| Heavy | Bigger shell | Snaps the tail boom off |
| Explosive | Blast on impact | A direct hit tears the rotor away and rips the hull open; those caught in the blast lose their canopy |

Holding fire heats the barrel: a gauge on the pedestal shows the heat, and if it overheats the gun won't
fire until it cools. Now and then a helicopter you shoot down drops a **supply crate** on a parachute.
Shoot it for **R** (rapid fire) or **+** (a repair kit).

**Gunships and the Baron.** From level 4, dark armored gunships stop to hover and fire rockets at your gun.
Get them first, and shoot their rockets down too. From level 9 comes **the Baron**, an enemy ace in a red
helicopter who weaves, fires and keeps coming back.

**Bomber raids.** A scout bomber flies over at level 6. After level 12 the helicopters leave and armored
B-29 bombers fly in at the top of the screen and drop aimed bombs. Bombers and bombs can be shot down, but
they take several hits. Each run a bomber picks how its bombs come down, so no two runs look alike: an
unevenly spaced stick, a tight cluster, a scatter of bombs falling at odd moments and slants, or a bracket
of two quick salvos landing either side of the gun. A bomber shot down comes apart: its tail tears off, it plunges nose first shedding
pieces, and it crashes near where it was hit with a blast that kills soldiers nearby, then burns. Every
third raid ends with **the Superfortress**, a giant boss bomber with a health bar. Bombs landing on the
ground also blow apart any soldier standing nearby. A helicopter or a falling bomb is worth 100 points, a
paratrooper 75, a rocket 200, a gunship 300 and a bomber 400.

**Armor and the repair crew.** A direct bomb hit costs the gun 2 armor, a hit on the pedestal or a rocket
costs 1. At 0 it blows up. While the gun is damaged, women from the camp come out to repair it as you fire:
two climb ladders and weld the gun, two bolt patches onto the pedestal. Once the gun is whole they keep
going and bolt on **steel plating**: up to 4 points of extra armor, and while it holds, every hit does a
point less damage (but always at least 1). A bomb landing near them scatters
them, so shoot down bombs aimed near the gun even when they would miss it.

**Life in the camp.** Lookouts in the watch towers call out incoming bombers and gunships, and a red marker
at the edge of the screen shows where they'll appear. In quiet moments the women play volleyball, sunbathe,
dance to the music and have water-pistol fights. They cheer your big shots, duck from falling bombs, throw a
bucket of water over a hot gun, and carry fallen crates to it.

**Scenes and twists.** The game starts in the jungle. After each raid it moves on to another scene: the
river, the mountains (where low clouds can hide the helicopters), the beach, the monsoon (rain and
lightning) or the burning village. After the first cycle each new wave also brings a twist, in turn: a
**helicopter rush** or a **gunship wing**.

**Scores and ranks.** Total score earns a US Army rank, from Recruit up to General of the Army, with its
insignia shown beside it: chevrons, bars, oak leaves, the colonel's eagle and the generals' stars. When
the game ends, the GAME OVER screen shows how it went (accuracy, best combo, what you shot down, the points
earned in each wave), and a
score that makes the top 10 goes straight into the table. On Windows the table is saved to
`highscores.txt` in your own folder, `%APPDATA%\Firebase Thunder`, so it stays even if you uninstall the
game. On Android it is kept in the app's own storage, and uninstalling the app deletes it.

| Score | Rank | Insignia |
| --- | --- | --- |
| 0 | Recruit | none |
| 1,000 | Private | 1 chevron |
| 3,000 | Private First Class | 1 chevron, 1 rocker |
| 6,000 | Corporal | 2 chevrons |
| 10,000 | Sergeant | 3 chevrons |
| 15,000 | Staff Sergeant | 3 chevrons, 1 rocker |
| 21,000 | Sergeant First Class | 3 chevrons, 2 rockers |
| 28,000 | Master Sergeant | 3 chevrons, 3 rockers |
| 36,000 | Sergeant Major | 3 chevrons, 3 rockers, a star |
| 45,000 | Second Lieutenant | gold bar |
| 54,000 | First Lieutenant | silver bar |
| 64,000 | Captain | 2 silver bars |
| 75,000 | Major | gold oak leaf |
| 87,000 | Lieutenant Colonel | silver oak leaf |
| 100,000 | Colonel | silver eagle |
| 120,000 | Brigadier General | ★ |
| 140,000 | Major General | ★★ |
| 165,000 | Lieutenant General | ★★★ |
| 200,000 | General | ★★★★ |
| 300,000 | General of the Army | ★★★★★ |

## Tuning

`settings.txt` controls speeds, point values, upgrade thresholds, the enemies, the repair crew, the
gun's rate of fire and heat, music volume, and more, including a `Difficulty` setting (0 easy, 1 normal,
2 hard), and on Windows `WindowsSpeed`, the game's pace (40 steps a second; 60 is as fast as on phones).
Each line has a comment explaining it. Out-of-range values are corrected on startup.

It sits next to `FirebaseThunder.exe`: in `%LOCALAPPDATA%\Programs\Firebase Thunder` if you used the
installer, or in your own folder if you used the zip. Delete it (or any line in it) to use the built-in
defaults. Installing a new version replaces `settings.txt` with the new one, so balance changes take
effect, and keeps your old file as `settings-backup.txt`; copy back any lines you changed.

On Android the game uses the standard settings; the file is kept inside the app, where it can't be edited.

## License

Firebase Thunder is freeware: free to download, play and share unchanged. It may not be sold or modified.
See [LICENSE](LICENSE) for the full terms.
