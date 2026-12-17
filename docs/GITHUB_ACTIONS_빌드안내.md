# GitHub Actions 빌드 켜는 방법 (APK / AAB)

이 저장소에는 안드로이드 프로젝트는 다 들어 있지만, **워크플로 파일만 아직 없습니다.**
Pickle의 GitHub 연결 권한에 `Workflows`(워크플로 파일 쓰기) 권한이 없어서 자동으로 올릴 수 없었습니다.
아래 중 하나만 하면 Actions에서 빌드가 돌아갑니다.

## 방법 1 — 웹에서 파일 한 번 붙여넣기 (가장 간단)

1. https://github.com/pilgoo86-ui/Kpg 접속 → 로그인
2. **Add file → Create new file**
3. 파일 이름 칸에 `.github/workflows/build-geumeum.yml` 입력
4. 아래 코드 블록 내용을 통째로 붙여넣기 → **Commit changes**
5. **Actions** 탭 → 왼쪽 "Build Android (APK / AAB)" → **Run workflow**
6. 끝나면 그 실행 화면 아래 **Artifacts** 에서
   - `geumeum-debug-apk` : 지인에게 보낼 테스트용 APK
   - `geumeum-release-aab` : Play Console 업로드용 AAB
   를 내려받습니다.

## 방법 2 — Git이 있는 PC에서

```bash
git clone https://github.com/pilgoo86-ui/Kpg.git && cd Kpg
mkdir -p .github/workflows
# 아래 YAML을 .github/workflows/build-geumeum.yml 로 저장한 뒤
git add .github/workflows/build-geumeum.yml
git commit -m "빌드 워크플로 추가"
git push
```

## 워크플로 파일 내용

```yaml
name: Build Android (APK / AAB)

on:
  workflow_dispatch:
  push:
    branches: [main]

env:
  KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
  KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
  KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
  KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 50

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install SDK packages (platform 36 / build-tools)
        run: |
          yes | sdkmanager --licenses > /dev/null 2>&1 || true
          sdkmanager --install "platform-tools" "platforms;android-36" "build-tools;35.0.0"

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.11.1'

      - name: Install npm dependencies (Capacitor)
        run: npm install --no-audit --no-fund

      - name: Capacitor sync (www → android)
        run: npx cap sync android

      - name: Prepare Gradle wrapper
        working-directory: android
        run: |
          if [ ! -f gradlew ]; then
            gradle wrapper --gradle-version 8.11.1
          fi
          chmod +x gradlew
          ./gradlew --version

      - name: Restore release keystore (optional)
        if: env.KEYSTORE_BASE64 != ''
        working-directory: android
        run: |
          echo "$KEYSTORE_BASE64" | base64 -d > release.keystore
          cat > keystore.properties <<PROPS
          storeFile=release.keystore
          storePassword=$KEYSTORE_PASSWORD
          keyAlias=$KEY_ALIAS
          keyPassword=$KEY_PASSWORD
          PROPS

      - name: Build debug APK
        working-directory: android
        run: ./gradlew assembleDebug --no-daemon --stacktrace

      - name: Build release AAB
        working-directory: android
        run: ./gradlew bundleRelease --no-daemon --stacktrace

      - name: Collect outputs
        run: |
          mkdir -p out
          cp android/app/build/outputs/apk/debug/*.apk out/ 2>/dev/null || true
          cp android/app/build/outputs/bundle/release/*.aab out/ 2>/dev/null || true
          ls -la out
          test -n "$(ls out/*.apk 2>/dev/null)" || { echo "APK not found"; exit 1; }

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: geumeum-debug-apk
          path: out/*.apk
          if-no-files-found: error
          retention-days: 90

      - name: Upload AAB
        uses: actions/upload-artifact@v4
        with:
          name: geumeum-release-aab
          path: out/*.aab
          if-no-files-found: warn
          retention-days: 90
```

## 서명에 대해

키스토어 시크릿(`ANDROID_KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`)을
등록하지 않으면 AAB는 **서명되지 않은 채** 나옵니다. Play Console 업로드 전에 서명이 필요합니다.
