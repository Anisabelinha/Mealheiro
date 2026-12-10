# Mealheiro: building the apps on GitHub (step by step)

This folder now contains three versions of Mealheiro, built from the same app:

* **Web app** (`index.html`): what you already use. It's still served by GitHub Pages and is the **iPhone** version: open it in Safari › Share › **Add to Home Screen**.
* **Android** (including Fairphone): GitHub builds **mealheiro.apk**.
* **Mac, Windows and Linux**: GitHub builds a `.dmg`, an `.exe` and an `.AppImage`.

## 1. Upload the files into your existing `mealheiro` repository

1. Open **github.com/Anisabelinha/mealheiro** and click **Add file › Upload files**.
2. Unzip `mealheiro-app-project.zip` and open the folder `mealheiro` inside it.
3. **Mac only:** press **Cmd + Shift + .** (full stop) in Finder to show hidden items. You must now also see `.github` and `.gitignore`.
4. Select **everything inside** the `mealheiro` folder and drag it onto the GitHub page. Files with the same name (like `index.html`) are replaced. That's intended: it's the new version.
5. Click **Commit changes**.

> If `.github` did not upload, click **Add file › Create new file**, type `.github/workflows/build-android.yml`, paste in that file's contents
> (open it from the zip with TextEdit or Notepad), and commit. Do the same for `.github/workflows/build-desktop.yml`.

## 2. Add the signing key (once)

The Android app is signed with the same private key as Wisdom Gems. Use the same file, **Wisdom-Gems-signing-key.txt**:

1. In the repository, go to **Settings › Secrets and variables › Actions**.
2. Click **New repository secret**. Name: `WG_KEYSTORE_PASSWORD`. Secret: the password line from the file.
3. Click **New repository secret** again. Name: `WG_KEYSTORE_B64`. Secret: the long line from the file.

## 3. Let GitHub build

Open the **Actions** tab. The two builds (Android, and Mac/Windows/Linux) take about 10–20 minutes.
If the Android build finished before you added the secrets, open **Actions › Build Mealheiro Android app › Run workflow** to run it again.
If a build shows a red ✗, copy its error and send it to Claude.

## 4. Download and install

Everything appears under **Releases** (on the right of the repository's main page).

* **Android:** download **mealheiro.apk** on the phone and open it. Allow installing unknown apps if asked.
* **Mac:** open the `.dmg` and drag the app to Applications. The first time, go to **System Settings › Privacy & Security › Open Anyway**.
* **Windows:** run the `.exe`. If warned, click **More info › Run anyway**.
* **Linux:** download the `.AppImage`, right-click › Properties › allow executing, then open it.

## 5. Your existing data

Each app (web, Android, desktop) keeps its own data on its device. To move your entries into a new app, make a copy/backup in the version you use now, then open it in the new one, or simply use the **Wi-Fi sync**.
