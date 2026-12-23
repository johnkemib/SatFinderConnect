
## Build from GitHub on a phone (no PC)
Create a GitHub repository, upload the **contents** of this project at the repository root, including the hidden `.github/workflows/build-apk.yml` file. GitHub mobile browser: Actions > Build SatFinder APK > Run workflow. Once the job succeeds, open its run page, scroll to Artifacts and download `SatFinderConnect-debug-apk`. Unzip it to get `app-debug.apk`. You may need Desktop site mode in your browser. The workflow uses Gradle 8.7 without requiring a wrapper. No build has been run or verified in this environment.
