# Cricket Calculator Pro — rebuilt Android project

This is a fresh Android WebView implementation inspired by the uploaded Cricket Calculator Pro APK. It includes scoring controls, batter/striker management, wicket and run-out dismissal selection, wide/no-ball with additional runs on the same delivery, bye/leg-bye, undo, innings transition, over-by-over notation, and the Last Man Batting switch.

## Build APK with GitHub Actions
1. Create a new GitHub repository.
2. Upload the contents of this folder (including the hidden `.github` folder) to the repository root.
3. Open **Actions** → **Build Cricket Calculator Pro APK** → **Run workflow**.
4. When the run succeeds, download the `cricket-calculator-pro-debug-apk` artifact and extract `app-debug.apk`.
5. Install the APK on Android. You may need to allow installation from your browser or file manager.

The project uses Android Gradle Plugin 8.7.3, Gradle 8.9 and Java 17.
