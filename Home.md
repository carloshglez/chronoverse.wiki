Welcome to the chronoverse wiki!

**Released Versions**

rc-v1.1.0
* Add About view
* Add Awards view
* Implement awards logic

rc-v1.2.0
* Add Redux
* Add Select Game view
* Add Spacerace game mode
* Add lock to modes (Awards)
* Fix localstorage
* Add Sounds
* Move SpaceRace ship with sensor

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


***

**Future Versions...**

rc-v1.3.0
* Use array objects for each component values.
* Add AI Battle game mode (mode logic | Update control panel for this mode)
* Add lock to new mode (Achievements)
* Implement damage logic (progress bar indicator)


***

```
npm install
npm run-script build-prod
cordova platform add android
cordova build android --release
cd C:\Users\CarlosHoracio\AppData\Local\Android\Sdk\build-tools\27.0.3
.\zipalign.exe -v -p 4 C:\Users\CarlosHoracio\Desktop\app-release-unsigned.apk C:\users\CarlosHoracio\Desktop\android-aligned.apk
.\apksigner.bat sign --ks C:\Users\CarlosHoracio\Proyectos\Util\my-release-key.jks --out C:\Users\CarlosHoracio\Desktop\Chronoverse.apk C:\Users\CarlosHoracio\Desktop\android-aligned.apk
```