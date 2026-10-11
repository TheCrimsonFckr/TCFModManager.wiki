Starts the install rather than making you go and find it. It is the first page in the sidebar, and on a machine that only plays it is the only one you need before a session.

- **Start server** runs this install's server in its own console window. It keeps running if you close the app - press **Stop** or close its window when you are done.
- **Open launcher** opens `SPT.Launcher.exe`, where you pick a profile and start the game. Start the server first; the launcher has nothing to log in to without one.
- **Restart** and **Stop** sit beside it, enabled only while the server is actually running. Both ask first, on the card, because a raid in progress does not survive either and there is no undo. Stop leaves the server down until you start it again.
- Only this install's server counts. A second SPT install's server running on the same machine is neither shown as running here nor stopped.
- **Server log** under the server card shows what the server is writing, live, and opens by itself when the server runs without its window. It reads like a console - dark, with errors in red and warnings in yellow - and the mouse wheel over it scrolls only the log; the page scrolls again once the log is at its end and the wheel has rested a moment. **Open logs folder** goes to the files.
- **Close game** on the launcher card closes Escape From Tarkov, after asking. Tick **Close the game when the server stops** and the game goes whenever this install's server stops - **Stop**, its window closed, or a crash. Stop then closes the game first, while the server can still answer it; a restart from this page doesn't count.
- **Mod tools** lists every program a mod put in your SPT folder - SVM's Greed, give-ui, and the like - with **Open**, its folder, and **Hide** for anything that isn't meant to be opened. A tool that needs the server running, or stopped, says so.
- **Fika headless client** gets its own card, and only on a setup that has a headless launcher. A headless hosts raids for other people rather than being the one you play on, so it never shares a button with the game.

## When the app closes or opens with the server up
The server keeps running without the app. If this install's server is still up when you close the app - or quit it from the tray - you're asked: **Stop it and close**, **Leave it running**, or **Cancel**. If the app opens on a server that's already running (left up last time, or started some other way), it says so and offers **Go to Play**, **Stop it** or **Leave it running**. Nothing is asked when the app closes for its own update, or when Windows signs out.

## Starting SPT (Options)
**Options - Starting SPT** has two switches:
- **Open the launcher once the server is up** - after Start server, the page waits until the server is listening on its port (from its `http.json`, and 6969) and then opens the launcher. A heavily modded server gets three minutes.
- **Run the server without its window** - no console window; the server log on this page shows what it is doing, and Stop closes it properly. It still keeps running if you close the app.

## Play from the app (experimental)
**Options - Start the game from this app** (off by default) adds a **Play** card: pick a profile and press **PLAY**. It starts the server if it isn't running, waits for it, does what the SPT launcher does - checks the server and `spt-core.dll` are the same SPT version, cleans up the same files, applies SPT's game patch, fetches missing mod bundles - and starts the game, with no SPT launcher window. The **...** beside PLAY has wipe on next start, new profile, delete profile (a copy of your profiles is kept first), clear cache, and the SPT launcher. The SPT launcher's own settings (files it leaves alone, Clear cache on launch) are followed.

> [!WARNING]
> This copies what SPT 4.1's launcher does, read from its source - it is not made or supported by the SPT team. It works on SPT 4.1.3 and later in 4.1 only; SPT 4.0's launcher runs a game ownership check this app does not stand in for, so on 4.0 the card points you at the launcher. If the game won't start or acts strangely, switch it off and use the SPT launcher, and say it was started from this app when asking for help.

## Before you join
The page checks your install against the mod list you are following - your own, or one a server published - and says what is outstanding, with versions where a version is wrong: *SAIN (3.0.0 → 3.1.2)*. **Check again** re-runs it. When you are behind a server's list, **Review and install** opens that list on the Mod lists page with its preview already done.

It never blocks a launch. The mods it names may not matter for the raid you are about to play, the server may be wrong, and a launch held up by a warning nobody can override is worse than a mismatch.

> [!NOTE]
> The Fika headless client can be restarted but not stopped from here - close its own window if you want it down.
