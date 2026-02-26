# my_flutter_app

A new Flutter project, configured to build an Android APK via GitHub Actions.

## Project Structure
This project is a standard Flutter application, augmented with specific configurations to meet the M-Core Studio Android project mandate:

- **Flutter Application:** Core UI logic is in `lib/main.dart`.
- **GitHub Workflow:** The `.github/workflows/main.yml` file is set up to automatically build an Android APK on every push to the `main` branch, utilizing Java 17, Flutter 3.0.0, and Gradle 8.x.
- **Android Sub-project:** The `android/` directory contains the Gradle-based Android project. It's configured with `compileSdk 34` and `applicationId "com.mcore.app"` as mandated.
- **Dockerfile:** A `Dockerfile` is provided for setting up an environment with OpenJDK 17, Android SDK command-line tools, and Flutter SDK, allowing for containerized builds.
