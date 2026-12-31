name: Build APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: 8.10.2 }
      - run: |
          unzip -q AaiyraAssistant*.zip -d p
          curl -fLO https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
          unzip -q vosk-model-small-en-us-0.15.zip
          mkdir -p p/app/src/main/assets
          mv vosk-model-small-en-us-0.15 p/app/src/main/assets/model
          echo v1 > p/app/src/main/assets/model/uuid
          cd p && gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: Aaiyra-APK
          path: p/app/build/outputs/apk/debug/app-debug.apk
