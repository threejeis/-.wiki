# Setup
```
brew cask install android-sdk android-platform-tools android-ndk android-studio
sdkmanager --update
sdkmanager "platforms;android-27"

export ANDROID_SDK_ROOT=/usr/local/share/android-sdk
export ANDROID_NDK_HOME=/usr/local/share/android-ndk
```

* Build without IDE
  * https://medium.com/@authmane512/how-to-build-an-apk-from-command-line-without-ide-7260e1e22676
