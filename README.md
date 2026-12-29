# Keepy Uppy

A simple tap game for kids: keep the balloon off the ground, but don't tap it so high it flies off the top.

![Keepy Uppy title screen](screenshots/title-screen.png)

## Play in a browser
Open the GitHub Pages site for this repo, or open `index.html` in any browser.

## Modes
- **Toddler:** up and down only, tap anywhere. The balloon bounces off the top instead of ending the run, and you need to let it fall a bit before the next tap counts.
- **Easy:** gentle sideways drift, tap anywhere.
- **Medium:** more drift, tap the balloon itself.
- **Hard:** the most drift, tap the balloon itself.

Easy, Medium and Hard speed up every 15 seconds. Pick a balloon color on the title screen. The Sound button turns the music and sound effects on or off. The Records screen shows your past games, saved only on your device.

## Android app
Download the APK from the latest Release and install it. Android will ask you to allow installs from this source once.

To build it yourself, see `android-app/` (Capacitor project):

```
cd android-app
npm install
npx cap sync android
cd android && ./gradlew assembleDebug
```

## Privacy
No accounts, no ads, no network calls. Records stay on your device.
