This guide will show you how to setup Flutter and the Openbook Android app for development on macOS.

### Install Homebrew

[Homebrew](https://brew.sh/index_de) is a package manager for macOS. Follow the instructions on the Homebrew website to install.

### Install Java and Android SDK

```bash
brew cask install homebrew/cask-versions/java8 android-sdk
```

### Prepare Android SDK for Flutter

Add this to your shell environment:
```bash
export ANDROID_SDK_ROOT="/usr/local/share/android-sdk"
```

Install Android SDK contents:
```bash
sdkmanager --install "tools"
sdkmanager --install "platform-tools"
sdkmanager --install "platforms;android-28"
sdkmanager --install "sources;android-28"
sdkmanager --install "build-tools;28.0.1"
sdkmanager --install "system-images;android-28;google_apis_playstore;x86_64"
```

### Install Dart SDK

```bash
brew tap dart-lang/dart
brew install dart
```

### Check your installation

The following command will check your system, by now you should be fine for Android development:
```bash
flutter doctor
```

### Create and start an Android emulator

Creates an Android emulator with the name "openbook", 1024MB of storage and the API level we installed before:
```bash
avdmanager create avd -n openbook -k "system-images;android-28;google_apis_playstore;x86_64" -c 1024M -d pixel_xl
```

Starts the emulator:
```bash
emulator -avd "openbook"
```