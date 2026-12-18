# Kingfisher-Duck 🦆

One-tap arcade game: guide a kingfisher-billed duck through willow vines and cattails, catch golden fish.
Web game in `www/index.html`, wrapped for iPhone with Capacitor, built by GitHub Actions.

## Play in a browser
Open `www/index.html`.

## Push to GitHub
```bash
git init && git add . && git commit -m "Kingfisher-Duck"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/kingfisher-duck.git
git push -u origin main
```
The **iOS Simulator Build** workflow runs automatically (Actions tab). It creates the `ios/` project for you if it's missing.

## Before shipping: change the bundle ID
Replace `com.yourname.kingfisherduck` in `capacitor.config.json` and in `.github/workflows/ios-testflight.yml`.

## Ship to iPhone (TestFlight)
Needs an Apple Developer account ($99/yr). Create an App ID and an App Store Connect app record with your bundle ID, an **Apple Distribution** certificate (.p12), an **App Store** provisioning profile, and an App Store Connect API key (.p8).

Add these repo secrets (Settings → Secrets and variables → Actions):

| Secret | Value |
|---|---|
| `APPLE_TEAM_ID` | 10-character team ID |
| `IOS_CERT_P12_BASE64` | `base64 -i cert.p12` |
| `IOS_CERT_PASSWORD` | .p12 password |
| `IOS_PROFILE_BASE64` | `base64 -i profile.mobileprovision` |
| `ASC_KEY_ID` | API key ID |
| `ASC_ISSUER_ID` | API issuer ID |
| `ASC_KEY_P8_BASE64` | `base64 -i AuthKey_XXXX.p8` |

Then run **Actions → iOS TestFlight → Run workflow**. Install via the TestFlight app.

## App icon
Put a 1024×1024 `assets/icon-only.png` in the repo and run `npx @capacitor/assets generate --ios`, then commit `ios/`.
