# 그믐야행 Android 프로젝트 (Capacitor 6)

```bash
npm install
npx cap sync android      # www/index.html → android/app/src/main/assets/public
cd android && ./gradlew assembleDebug     # 테스트용 APK
cd android && ./gradlew bundleRelease     # Play 업로드용 AAB (서명은 keystore.properties 필요)
```

- Gradle 래퍼(jar)는 저장소에 포함하지 않았습니다. 없으면 `gradle wrapper --gradle-version 8.11.1` 로 생성하세요.
- 서명: `android/keystore.properties`(예: `storeFile=release.keystore`)를 만들면 릴리스 AAB에 자동 서명됩니다.
- GitHub Actions로 빌드하려면 이 폴더 내용을 저장소 루트에 올리고 Actions 탭에서 실행하세요.
- 자세한 절차: `../store_assets/PLAY_STORE_GUIDE.md`
