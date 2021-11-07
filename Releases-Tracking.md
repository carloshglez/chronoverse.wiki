**Released Versions**

rc-v1.1.0
* Add _About_ view
* Add _Awards_ view
* Implement _Awards_ logic

rc-v1.2.0
* Add Redux
* Add _Select Game_ view
* Add _SpaceRace_ Game mode
* Add lock to modes (Awards)
* Fix localstorage
* Add Sounds
* Move _SpaceRace_ ship with sensor

rc-v1.2.5
* Refactor components
* Implement progress bar for shield indicator.
* Implement flash effect for shield indicator.
* Apply shadowBlur effect for ship shield.
* Add decimal format to score numbers.
* Remove button hover border.

rc-v1.2.6
* Add language and sound settings
* Add settings view

rc-v1.2.8
* Add AI _Battle_ Game mode
* Add Life Score to the score panel (progress bar indicator)
* Use Life Score in _Battle_ Game mode
* Update dependencies
* Fix decimal format and select game scroll for web

rc-v1.2.9
* Apply some Google new policies

rc-v1.3.0
* Update dependencies
* Update cordova for android 11 building
* Fix select game bug affecting "Battle" required score

rc-v1.3.1
* Add adaptative icon
* Use app bundle

***

**Next Versions...**

rc-v1.4.0
* Use array objects for each component values.
* Implement _two-players online_ Game mode.


***

Build App
```
npm install
npm run-script build-prod
cordova platform add android
cordova build android --release

// LEGACY STEPS
cp platforms\android\app\build\outputs\apk\release\app-release-unsigned.apk C:\Users\CarlosHoracio\Desktop\app-release-unsigned.apk
cd C:\Users\CarlosHoracio\AppData\Local\Android\Sdk\build-tools\27.0.3
.\zipalign.exe -v -p 4 C:\Users\CarlosHoracio\Desktop\app-release.aab C:\users\CarlosHoracio\Desktop\android-aligned.aab
.\apksigner.bat sign --ks C:\Users\CarlosHoracio\Proyectos\Util\my-release-key.jks --out C:\Users\CarlosHoracio\Desktop\Chronoverse.aab C:\Users\CarlosHoracio\Desktop\android-aligned.aab

// NEW STEPS
cp platforms\android\app\build\outputs\bundle\release\app-release.aab C:\Users\CarlosHoracio\Desktop\app-release.aab
cd C:\Users\CarlosHoracio\AppData\Local\Android\Sdk\build-tools\30.0.3\
.\zipalign.exe -v -p 4 C:\Users\CarlosHoracio\Desktop\app-release.aab C:\users\CarlosHoracio\Desktop\android-aligned.aab
.\apksigner.bat sign --min-sdk-version 19 --ks C:\Users\CarlosHoracio\Proyectos\Util\my-release-key.jks --out C:\Users\CarlosHoracio\Desktop\Chronoverse.aab C:\Users\CarlosHoracio\Desktop\android-aligned.aab
```

[apksigner info](https://developer.android.com/studio/command-line/apksigner)