# Game No Shame — iOS App Project

This is a Capacitor project that wraps the Game No Shame game (`www/index.html`) into a real iOS app you can run on your iPhone.

**Important:** Online multiplayer, chat, and friends are in the Muse web version of Game No Shame. This offline HTML version has the local games (single player + 2 player on same device, including proper Pool). It works without internet.

## What you need

- A **Mac** (iOS apps can only be built on macOS)
- **Xcode** (free from the Mac App Store)
- **Node.js** (from https://nodejs.org)
- Your **Apple ID** (free works for running on your own iPhone)

## Exact steps

1. Unzip this project and open Terminal in the project folder.

2. Install dependencies:
   ```
   npm install
   ```

3. Add the iOS platform:
   ```
   npx cap add ios
   ```

4. Sync the game into the iOS project:
   ```
   npx cap sync
   ```

5. Open the project in Xcode:
   ```
   npx cap open ios
   ```
   (Or open `ios/App/App.xcworkspace` in Xcode manually.)

6. In Xcode, select the **App** target → **Signing & Capabilities** → choose your **Team** (sign in with your Apple ID under Xcode → Settings → Accounts). Keep "Automatically manage signing" on. If the bundle identifier `com.aditya.gamenoshame` is taken, change it slightly (e.g. add your name/number).

7. Connect your iPhone with a cable, select it as the run destination at the top of Xcode, and press **Run (▶)**.

8. First time only: on your iPhone go to **Settings → General → VPN & Device Management** and trust your developer certificate. Then open **Game No Shame** from your home screen.

Note: With a free Apple ID, the app stops working after 7 days and you need to run it from Xcode again. 

## TestFlight / App Store

To share the app with others via **TestFlight** or publish on the **App Store**, you need the **Apple Developer Program — $99/year** (https://developer.apple.com/programs/). After enrolling: in Xcode use **Product → Archive**, then upload to App Store Connect and add testers in TestFlight.

## Updating the game later

Replace `www/index.html` with the new game file, then run:
```
npx cap sync
```
and run again from Xcode.

## Project structure

- `www/index.html` — the full game (offline)
- `capacitor.config.ts` — appId `com.aditya.gamenoshame`, appName `Game No Shame`, webDir `www`
- `package.json` — Capacitor dependencies (@capacitor/core, @capacitor/ios, @capacitor/cli)

---

## Windows route (no Mac) — GitHub builds it free, AltStore installs it

You do not need a Mac. GitHub gives a free Mac in the cloud to build the app, and AltStore/SideStore installs it on your iPhone from Windows with your free Apple ID.

### Step 1 — Put the project on GitHub (free)
1. Make a free account at https://github.com
2. Click **New repository**, name it `game-no-shame-ios`, keep it **Public** (public repos get free Mac builds), click **Create**.
3. Click **uploading an existing file**, drag all files/folders from this project (including the hidden `.github` folder), and click **Commit changes**.
   - Tip: if `.github` does not upload by drag-drop, in the repo click **Add file → Create new file**, type `.github/workflows/ios.yml` as the file name, and paste the contents of that file from this project.

### Step 2 — Build the IPA on GitHub's Mac
1. In your repo, open the **Actions** tab.
2. Click **Build iOS IPA (unsigned)** → **Run workflow** → **Run workflow**.
3. Wait a few minutes. When it shows a green tick, open that run.
4. At the bottom, under **Artifacts**, download **Game-No-Shame-iOS-IPA**. Unzip it — inside is `Game-No-Shame-unsigned.ipa`.

### Step 3 — Install on iPhone from Windows (AltStore, free Apple ID)
1. On Windows, install **iTunes** (from Apple's website, not the Microsoft Store version) and **iCloud** (from Apple's website), sign in to iCloud.
2. Download **AltServer** from https://altstore.io and install it. Run AltServer (it sits in the system tray near the clock).
3. Connect your iPhone to the PC with a cable, unlock it, tap **Trust**.
4. Click the AltServer tray icon → **Install AltStore** → choose your iPhone → sign in with your **Apple ID** (free is fine; this is Apple's own sign-in used only to sign the app for your phone).
5. On iPhone: **Settings → General → VPN & Device Management** → trust your Apple ID.
6. Open **AltStore** on iPhone → **My Apps** → **+** → choose `Game-No-Shame-unsigned.ipa` (send it to the phone via Files/iCloud Drive, or pick it from AltServer's "Sideload .ipa" option on PC).
7. **Game No Shame** appears on your home screen. Play!

SideStore (https://sidestore.io) works the same way if you prefer it.

### Important notes (free Apple ID)
- The app **expires after 7 days**. AltStore refreshes it automatically when your phone and PC are on the same Wi-Fi with AltServer running; otherwise open AltStore and tap **Refresh All**.
- Free Apple ID = max **3 sideloaded apps** at a time.
- No $99/year needed for your own phone. That fee is only for TestFlight/App Store sharing with everyone.
- This offline build has local games only; online multiplayer/chat/friends stay in the Muse web version.

App icon: resources/app-icon.png (1024x1024). In Xcode: Assets.xcassets > AppIcon, drag this PNG in. Or use @capacitor/assets: npx capacitor-assets generate --ios
