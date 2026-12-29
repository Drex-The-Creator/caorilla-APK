# THE CAORILLA WAR

A VR team game for Meta Quest 2, Quest 3 and Quest 3S. Gilla team against Gorilla Tag team, with guns, grabbing, and a sunset battlefield.

Created by **Otto/Drex**. Made with help from ChatGPT and Claude.

**Version:** 0.1.0 (first playable build)
**Platform:** Meta Quest 2, Quest 3, Quest 3S (standalone Android, OpenXR)

---

## Install

You install the game from an APK file on your PC, the same way as any test build. You need a PC with a USB cable that carries data, not just power.

### What you need
- A Meta Quest 2, Quest 3 or Quest 3S
- A free Meta developer account at developers.meta.com
- Meta Horizon app on your phone
- Meta Quest Developer Hub or SideQuest on your PC
- The file **TheCaorillaWar.apk**

### Option A: Install from your PC
Use the steps below. You need a PC, a USB cable and Developer Mode.

### Step 1: Turn on Developer Mode
1. Open the **Meta Horizon** app on your phone and sign in.
2. Tap your headset, then **Headset settings**.
3. Turn on **Developer Mode**. Sign in to your developer account if it asks.
4. Restart the headset if it asks.

### Step 2: Connect the headset
1. Plug the headset into your PC with the USB cable.
2. Put the headset on and press **Allow** when it asks to allow USB debugging. Tick **Always allow from this computer** if you want.

### Step 3: Install the APK
Pick one of these:

**With Meta Quest Developer Hub**
1. Open the app and select your headset.
2. Drag **TheCaorillaWar.apk** into the window, or click **Install APK** and choose the file.

**With SideQuest**
1. Open SideQuest and wait until it shows your headset as connected.
2. Drag **TheCaorillaWar.apk** onto the SideQuest window.

**With the command line** (if you already use adb)
```
adb install -r TheCaorillaWar.apk
```
The `-r` keeps your account and saved data when you install a new version.

### Step 4: Open the game
1. In the headset, open **Library**.
2. Choose the three dots or the **Unknown Sources** filter, then pick **THE CAORILLA WAR**.
3. At the name screen, choose your name. It's permanent for your account.

### Updating
Install a newer APK the same way, over the old one. Don't uninstall first, or you'll lose your account.

### Troubleshooting
- **The headset doesn't show up:** try another USB cable or port, unplug and replug, and check that Developer Mode is on.
- **The install fails:** make sure the headset has enough free storage.
- **The game doesn't appear in Unknown Sources:** restart the headset, then look again.

### Option B: Install on the headset itself
You don't need a PC for this. Download the APK on the headset, then install it there.

1. Put the headset on and open the **Browser**. Go to the page where **TheCaorillaWar.apk** is shared, and download it.
2. When the download finishes, tap it. If it doesn't open, open the **Files** app, find the APK in your downloads, and tap it again.
3. Choose **Install** when it asks if you want to install this app.
4. Wait for it to say **Installed**.
5. The first time, it may say you need to allow this app to install apps. Tap it, turn on the switch so it turns blue, then go back and tap **Install** again.
6. Open the game from **Library > Unknown Sources**, or from the app list.

**Note:** this needs the install switch turned on for your browser or Files app. If you'd rather not turn it on, use Option A.

## Controls

**Quest**
- Move: push off and climb with your hands
- Turn: right stick
- Grab a weapon: squeeze the grip
- Shoot: right trigger
- Steady a gun: left grip with two hands
- Next item: A
- Reload: B
- Menu: Y

**PC (testing)**
- Look: mouse
- Move: WASD, jump with Space, crouch with Ctrl, run with Shift
- Shoot: left mouse, steady: right mouse
- Grab: E, next item: Q, reload: R, menu: Tab
- Free the mouse: Esc

## How to play

- Pick a team in the lobby. Gilla and Gorilla Tag fight across three maps.
- Each map has a safe spawn room. Weapons stand on the shelf there.
- Vote on the next map by slapping its picture on the voting board.
- Rooms have codes. Make a private room for your friends, or join a public one from the lobby computer.

## Settings

Open the lobby computer and go to **SETTINGS**. You can change:
- Comfort vignette, smooth or snap turning, snap angle
- Sound, radio volume, rain
- Main hand
- **BRIGHT FLASHES**: turn this off if flashing lights bother you. Gunfire then gives a soft, slow glow instead.

## Status

**Working in this build**
- Accounts, permanent names and rooms (online play)
- Teams, elimination, respawn
- Guns, grabbing and muzzle flashes
- Three maps and the lobby

**Planned for a later update**
- Vehicles

Gunfire flashes, network play and performance vary between headsets. Please report problems, with your headset model.

## Credits

**THE CAORILLA WAR** was created by **Otto/Drex**.

**Gorilla character:** "Chaotic Chimps Player Model" by FlexoFrogVR, changed for this game.
Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). FlexoFrogVR did not make or approve this game.

**Grass texture:** Babylon.js Assets, changed for this game.
Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Other textures and sky:** Poly Haven, Texture Haven, HDRI Haven and ambientCG, licensed CC0 (public domain).

**Font:** Press Start 2P by CodeMan38, SIL Open Font License.

**Word filter:** LDNOOBW list, CC BY 4.0.

Weapons and sounds were made for this game.
