<p align="center"><img src="screenshots/icon.png" width="96" alt="Constellation app icon"></p>
<h1 align="center">Constellation</h1>
<p align="center"><b>A habit tracker where every check-in lights a star.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="Constellation screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="Constellation screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="Constellation screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="Constellation screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="Constellation screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="Constellation screen 6"></p>

## About

Constellation makes habits feel like something worth keeping. Every habit you add becomes its own constellation, and every day you check in lights a new star. Over weeks the night sky fills in with the shape of your consistency.

Set a weekly goal for each habit, from once a week to every day, check in with one tap, and fix any missed day from the week strip. Each habit shows its current and best streak, total stars, progress toward this week’s goal and an 18-week heatmap. Milestones like 7, 30 and 100 days are celebrated with a haptic and a banner.

The home screen is a living 3D celestial globe of your stars.

## Features

- One-tap daily check-ins
- A constellation per habit that grows with each check-in
- Weekly goals with progress
- Current streak, best streak and total stars
- 18-week heatmap
- Edit past days
- Live 3D star globe

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/constellation/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/constellation.git
cd constellation
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.constellation` |
| Category keywords | habit tracker, streaks, goals, routine, self improvement, stars |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
