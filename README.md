# LCUMP

Online co-op for LEGO City Undercover on PC and Mac. Two players, each in their own game with the full screen. No split screen.

**This is a beta and it is not finished.** You will run into bugs. If that puts you off, come back in a few versions.

![The launcher](images/launcher.png)

## What works

- Free roam together: on foot, in cars, boats and helicopters, also both in the same car
- Missions. The first four have been played through with two players, the later ones are barely tested
- Studs, bricks, purchases, characters and vehicles count for both of you
- Joining through Steam, with an invite or from the main menu
- If you join later, you get the host's save automatically

## What doesn't (yet)

- More than two players. It's planned, but not soon
- Short cutscenes often only play for the person who started them
- In rare cases the game crashes when you leave the city
- Most testing happened on a home network, so tell me how it runs over the internet
- The Mac version is brand new and has only been tried on one MacBook Air so far

## You need

- The Steam version of LEGO City Undercover, for both players
- Windows, or a Mac with Apple silicon (M1 or newer) and macOS 27
- To be friends on Steam
- The same version of LCUMP on both computers. Windows and Mac can play together

Only the Steam version works, no other PC version and no consoles.

## Install on Windows

1. Download the setup from [Releases](../../releases/latest) and run it.
2. Windows will probably say it doesn't know the program, because the setup isn't signed with a paid certificate. Click "More info", then "Run anyway". If you don't want to do that, that's fair.
3. Press **Install**, then **Play**.

The launcher tells you when there is an update. To get rid of the mod, go to Settings and press Uninstall. Your game is back to normal after that.

You don't want to run the setup? You can also [copy the files yourself](manual-install/README.md). The same page explains what the launcher does.

## Install on a Mac

The game only exists for Windows. The app brings [Mach9](https://github.com/athei/mach9) to run it, so you don't need CrossOver or Rosetta. You need about 25 GB of free space.

1. Download `LCUMP-0.1.6-mac.dmg` from [Releases](../../releases/latest), open it and drag LCUMP to Applications. Any other folder works too.
2. Open LCUMP. macOS will block it, because I don't have a paid Apple developer account. Go to System Settings > Privacy & Security, scroll down and click **Open Anyway**. You only do this once.
3. Press **Set up Steam**, sign in and install the game. This is a separate Windows Steam inside the app, a Steam for Mac you may have is not used.
4. The mod is added when Steam is done. Then press **Play**.

If macOS asks about devices on local networks, allow it. The Mac app doesn't tell you about updates yet, so look here now and then.

To remove everything, delete the app and the folder `~/Library/Application Support/LCUMP`. **The game and your co-op saves are in that folder.**

## Play together

**Host:** main menu > Online Multiplayer > Host Game, invite your friend, pick a save. If the Windows firewall asks, allow it.

**Friend:** main menu > Online Multiplayer > Join Game, pick the host, then wait. Loading takes about half a minute.

In the game, the host can press F2 to invite. Some doors need both of you to confirm.

## Is my save safe?

Co-op uses copies. Your normal Steam saves are not touched, and the launcher also backs them up before it installs anything. Progress you make in co-op stays in the co-op save of the host.

## Other mods

They might work, they might not. If you use any, both players should have the same ones. The launcher recognizes [Kestrel Fusion](https://github.com/Kippie148/Kestrel-Fusion-Launcher), but I can't promise that the two get along.

## Something broke

In the launcher, go to Settings > Save report, then open an [issue](../../issues) and attach the file. Write down what you were doing and who was hosting. The report leaves out IP addresses, your Windows name and Steam IDs.

## The small print

LCUMP is a free fan project. It has nothing to do with the LEGO Group, TT Games or Warner Bros., and it contains no files from the game. You need your own copy.

Please don't sell it or upload it somewhere else, link here instead. Use it at your own risk.

The libraries inside LCUMP and their licenses are listed in `THIRD-PARTY-LICENSES.txt`, in the `payload` folder next to the launcher and in [`manual-install`](manual-install/THIRD-PARTY-LICENSES.txt).
