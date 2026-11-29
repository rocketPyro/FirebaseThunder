# Firebase Thunder

A Claude assisted remake of the old Apple II game, *Sabotage*.

You command a lone howitzer on a jungle firebase. Shoot down the helicopters, stop the paratroopers
before they land, and hold out through the bomber raids for as long as your armor lasts.

## Download and play

Get Firebase Thunder from the [latest release](https://github.com/rocketPyro/FirebaseThunder/releases/latest).

### Windows

Windows 10 or 11, in one of two ways:

- **Installer (recommended):** download `FirebaseThunder-2.1.1-setup.exe`, run it, accept the license and
  play. It installs just for you, with no administrator password, and adds Firebase Thunder to the Start
  menu. Uninstall it from **Settings > Apps**.
- **Zip:** download `FirebaseThunder-2.1.1.zip`, unzip it into a folder of its own and run
  `FirebaseThunder.exe`.

The installer isn't signed yet, so Windows may show *"Windows protected your PC"* the first time you run it.
To go ahead, click **More info**, then **Run anyway**.

### Android

Android 7.0 or later, on a 64-bit phone or tablet (practically every phone from the last six years). The app
asks for no permissions. It isn't on Google Play yet, so you install the file yourself:

1. On your phone, download `FirebaseThunder-2.1.1-android.apk` and open it.
2. If Android asks, allow your browser or file manager to **install unknown apps**.
3. If **Play Protect** says it doesn't recognise the app, tap **More details**, then **Install anyway**.

It plays full screen in landscape. Uninstall it like any other app.

## Controls

On Windows:

| Key | Action |
| --- | --- |
| Left / Right | Turn the cannon |
| Space | Fire |
| R | Restart |
| F11 | Full screen on and off |
| Esc | Exit |

On Android, with the on-screen buttons:

| Button | Action |
| --- | --- |
| ◄ / ► (bottom left) | Turn the cannon; hold to keep turning |
| FIRE (bottom right) | Fire; hold to keep firing |
| Back | Exit |

You can aim and fire at the same time with two fingers. After a game, tap **Play Again** to restart.

The game world is a fixed 1280x720 and is scaled to fit the window or screen, so it plays the same at any
size. On Windows the window can be resized; it looks best at 1920x1080.

## How it plays

**Wave 1: the helicopters.** Huey helicopters cross the sky at different heights and speeds. You hear
them coming before they fly into view, and the farther they are from your gun, the fainter they sound.
Shoot them down. They drop paratroopers: hit a parachute and the soldier falls to his death, or hit the
soldier himself and he bursts into a pink mist. Wrecks that fall onto other helicopters or parachutes
bring those down too (chain kills).

**The soldiers.** Troopers that land spend their time marching, or chatting up the women of the camp.
If enough of them land at once (7 with the default settings), they form a human pyramid beside the
cannon, one climbs up and plants dynamite, and the cannon is lost. Keep the landing count down.

**Firepower.** Points upgrade the shells, and bigger shells do more damage:

| Weapon | Effect | What it does to a helicopter |
| --- | --- | --- |
| Standard | Basic shell | Tips it over and it falls |
| Heavy | Bigger shell | Snaps the tail boom off |
| Explosive | Blast on impact | Also shatters the canopy |
| Mega | Huge blast | Also tears the rotor away and rips the hull open |

Each upgrade also changes how the gun looks and sounds, and makes shells fly faster.

**Bomber raids.** After level 12 the map changes, the helicopters leave, and armored bombers fly in at the
top of the screen and drop aimed bombs. Bombers and bombs can be shot down, but they take several hits.
Later raids bring more bombers, faster and with bigger bomb sticks. Bombs landing on the ground also blow
apart any soldier standing nearby. When the raid ends the game goes back to wave 1 with basic shells.

**Armor.** The cannon has a fixed pool of armor that is never repaired and carries over between waves.
A direct bomb hit costs 2, a hit on the pedestal costs 1. The pedestal cracks and the gun smokes as it
is damaged. At 0 armor it blows up and leaves a crater.

**Scores and ranks.** Total score earns a military rank, from Recruit up to Marshal, with a promotion
banner when you reach the next one. When the game ends, a score that makes the top 10 lets you enter your
name. The table, with the date of each score, is saved to `highscores.txt` in your own folder,
`%APPDATA%\Firebase Thunder`, so it stays even if you uninstall the game. On Android, tap the name prompt to
type your name with the phone's keyboard; the table is kept in the app's own storage, and uninstalling the
app deletes it.

| Score | Rank | Score | Rank |
| --- | --- | --- | --- |
| 0 | Recruit | 9,000 | Captain |
| 500 | Private | 14,000 | Major |
| 1,500 | Corporal | 21,000 | Colonel |
| 3,000 | Sergeant | 30,000 | General |
| 5,500 | Lieutenant | 45,000 | Marshal |

## Tuning

`settings.txt` controls speeds, point values, upgrade thresholds, soldier and bomber behavior, armor, and
more. Each line has a comment explaining it. Out-of-range values are corrected on startup.

It sits next to `FirebaseThunder.exe`: in `%LOCALAPPDATA%\Programs\Firebase Thunder` if you used the
installer, or in your own folder if you used the zip. Delete it (or any line in it) to use the built-in
defaults. Installing a new version keeps your own `settings.txt`.

On Android the game uses the standard settings; the file is kept inside the app, where it can't be edited.

## License

Firebase Thunder is freeware: free to download, play and share unchanged. It may not be sold or modified.
See [LICENSE](LICENSE) for the full terms.
