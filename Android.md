# Setup
```
brew cask install android-sdk android-platform-tools android-ndk android-studio
sdkmanager --update
sdkmanager "platforms;android-27"

export ANDROID_SDK_ROOT=/usr/local/share/android-sdk
export ANDROID_NDK_HOME=/usr/local/share/android-ndk
```

* https://medium.com/@cesarmcferreira/mastering-the-terminal-side-of-android-development-e7520466c521
* https://medium.com/@authmane512/how-to-build-an-apk-from-command-line-without-ide-7260e1e22676
* https://android.jlelse.eu/how-i-reduced-my-android-build-times-by-89-4242e51ce946

# Android Studio Keymap
| Description | Keys |
| --- | --- |
| Maximize/minimize editor | Control + Command + F12 |
| Find class | Command + O |
| Find file  | Command + Shift + O |
| Toggle design / text view | Control + Shift + <- / -> |
| Return to editor window from a tool window | Esc |
| Hide active or last active tool window | Shift + Esc |
| Comment/uncomment with line comment | Command + / |
| Comment/uncomment with block comment | Command + Shift + / |
| Override methods | Control + O |
| Implement methods | Control + I |
| Quick documentation lookup | Control + J |
| Move Caret to Matching Brace | Control + M |
| Start New Line | Shift + Enter |
| Jump to source | F4 / Command + Down Arrow |
| Goto Declaration | Command + b |
| Go to Implementation | Command + Option + b |
| Go to Type Declaration | Command + Shift + b |
| Go to Super | Command + u |
| Navigate Tab Back/Forward | Command + [/] |
| Navigate Back/Forward | Command + Option + <-/-> |
| Go to last edit location | Command + Shift + Backspace |
| Duplicate current line or selection | Command + D |
| Delete current line | Command + Backspace |
| Reformat code	 | Command + Option + L |
| Select Word at Caret | Option + Up |
| Synchronize | Command + Option + Y |
| Go to next splitter | Option + -> |
| Go to previous splitter | Option + Shift + -> |
| Resize active tool window | Command + Shift + Up / Down |