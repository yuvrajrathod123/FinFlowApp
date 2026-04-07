# FinFlow Android App

WebView-based Android app that wraps the FinFlow personal finance web app.

## Setup — one time only

1. Put your `finflow_v10_7.html` file inside `app/src/main/assets/` and rename it to `index.html`
2. Push this entire folder to a GitHub repository
3. GitHub Actions will automatically build the APK

## Download your APK

1. Go to your GitHub repo → click **Actions** tab
2. Click the latest workflow run
3. Scroll down to **Artifacts** → click **FinFlow-debug-apk** to download
4. Unzip → you get `app-debug.apk`
5. Transfer to your Android phone and install

## Install on your phone

Enable "Install unknown apps":
- Android 8+: Settings → Apps → Special app access → Install unknown apps → Files → Allow
- Then open the APK file on your phone to install
