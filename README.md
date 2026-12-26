# LCUMP

Online co-op for LEGO City Undercover on PC. Two players, each in their own game with the full screen. No split screen.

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

## You need

- Windows and the Steam version of LEGO City Undercover, for both players
- To be friends on Steam
- The same version of LCUMP on both PCs

Only the Steam version works, no other PC version and no consoles.

## Install

1. Download the setup from [Releases](../../releases/latest) and run it.
2. Windows will probably say it doesn't know the program, because the setup isn't signed with a paid certificate. Click "More info", then "Run anyway". If you don't want to do that, that's fair.
3. Press **Install**, then **Play**.

The launcher tells you when there is an update. To get rid of the mod, go to Settings and press Uninstall. Your game is back to normal after that.

You don't want to run the setup? You can also [copy the files yourself](manual-install/README.md). The same page explains what the launcher does.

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
