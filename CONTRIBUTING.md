# Contributing & Forking Guide

Forks, mods, bug fixes, translations, and pull requests are welcome!

## 1. Fork & Clone

1. Click **Fork** at the top-right of [KaraZero0/DiceSoccerLeague](https://github.com/KaraZero0/DiceSoccerLeague).
2. Clone your fork on the default `unity` branch:
   ```bash
   git clone https://github.com/<your-username>/DiceSoccerLeague.git -b unity
   cd DiceSoccerLeague
   ```
3. Open the folder with **Unity 6 (`6000.6 LTS`)** (see [`ProjectSettings/ProjectVersion.txt`](ProjectSettings/ProjectVersion.txt)).

## 2. Running the Automated Verification Suite

Before opening a pull request, run the built-in headless verification test suite (tests match simulation, all 67 abilities, Wild/Whistle triggers, BuffBelt, catalog integrity, campaign unlocks, and achievements):

```bash
Unity -batchmode -nographics -quit -projectPath . \
  -executeMethod DiceSoccer.Editor.VerifyGameplaySimulation.RunTest \
  -logFile test_verify.log
```

Confirm `ALL GAMEPLAY, UI AND AUDIO VERIFICATION TESTS PASSED COMPLETELY!` in the log.

## 3. Building Mobile Binaries Locally

### Android (`.apk`)
No private keystore is required to test or develop your fork — if no signing environment variables are set, Unity builds a standard debug-signed APK:

```bash
Unity -batchmode -nographics -quit -projectPath . \
  -executeMethod DiceSoccer.Editor.ConfigureMobileBuild.BuildAndroid
```

To sign a release build with your own private keystore, supply environment variables (never commit `.keystore` / `.jks` / `.env` files to Git):

```bash
export DICE_SOCCER_KEYSTORE="/path/to/your-release.keystore"
export DICE_SOCCER_KEYSTORE_PASS="your-keystore-password"
export DICE_SOCCER_KEY_ALIAS="your-key-alias"
export DICE_SOCCER_KEY_PASS="your-key-password"
```

### iOS (Xcode Project -> `.ipa`)
```bash
Unity -batchmode -nographics -quit -projectPath . \
  -executeMethod DiceSoccer.Editor.ConfigureMobileBuild.BuildIOS
```
Open `Builds/iOS/Unity-iPhone.xcodeproj` in Xcode, or enable GitHub Actions on your fork to run `.github/workflows/build-ios.yml`.

## 4. Pull Request Guidelines

- Keep changes focused and faithful to the original 2012 *Dice Soccer* look & feel (optional modern QOL toggles belong in **Options**).
- Never commit signing keys, passwords, tokens, or `Library/` / `Builds/` artifacts.
- Include screenshots when modifying UI layouts or character rendering.
