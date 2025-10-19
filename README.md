# Bare React Native App (Repository Root)

This repository is configured to host a bare React Native project at the repository root (no Expo).

## Prerequisites
- Node.js LTS (check with `node -v`)
- npm or yarn (commands below use npm)
- Git
- iOS (macOS only): Xcode, Command Line Tools, CocoaPods (`sudo gem install cocoapods`)
- Android: Android Studio, Android SDK, at least one emulator or a device with USB debugging

## Initialize at the repository root

From the repository root directory:
```bash
npx react-native@latest init . --directory . --skip-git
