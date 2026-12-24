# github-workflows-build-apk.yml
Smart hatch 2
name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 21 }
      - name: Create Capacitor project
        run: |
          mkdir www && cp index.html www/
          npm init -y
          npm install @capacitor/core@7 @capacitor/android@7 @capacitor/app@7
          npm install -D @capacitor/cli@7
          echo '{"appId":"com.kimbowa.smarthatch","appName":"SmartHatch Pro","webDir":"www","server":{"androidScheme":"http","cleartext":true}}' > capacitor.config.json
          npx cap add android
          sed -i 's/<application/<application android:usesCleartextTraffic="true"/' android/app/src/main/AndroidManifest.xml
          grep -q VIBRATE android/app/src/main/AndroidManifest.xml || sed -i 's#<application#<uses-permission android:name="android.permission.VIBRATE"/>\n    <application#' android/app/src/main/AndroidManifest.xml
      - name: Build
        run: cd android && ./gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: SmartHatchPro-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk
