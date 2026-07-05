# 🚀 Stellar Escape

Pilot your ship left and right to dodge a nonstop stream of falling asteroids — every one you dodge adds to your score. One hit ends the run, so beat your saved high score and see how long you can survive.

Built entirely with React Native View components and shapes — no image assets required.

## 🎮 Gameplay

- Move your ship left and right to avoid falling asteroids.
- Every asteroid you dodge increases your score.
- One collision ends the game.
- Your highest score is saved locally and persists across sessions.

## ✨ Features

- Pure shape-based graphics — ship and asteroids drawn with React Native Views and styling, no images.
- Left / right movement controls with screen-boundary detection.
- Falling asteroids spawned at random positions with a continuous game loop.
- Collision detection between the ship and asteroids.
- Game Over screen with final score.
- Restart functionality that fully resets the game state.
- Persistent high score stored on-device using AsyncStorage.
- Modern UI with a gradient background and smooth animations.

## 🛠️ Tech Stack

- React Native
- Expo
- AsyncStorage — local high-score persistence
- expo-linear-gradient — gradient background

## 📋 Prerequisites

Before running the project, make sure you have:

- Node.js (LTS version recommended)
- npm (comes with Node.js) or yarn
- Expo Go app installed on your Android/iOS device
- A code editor such as VS Code

## ⚠️ Before You Build

- `app.json`'s `android.package` is already set to `com.karthikkondapalli.stellarescape`. Double-check this hasn't been claimed by anyone else before your first Play Store upload — package names must be globally unique.
- There is no `extra.eas.projectId` yet. The first time you run `eas build`, the EAS CLI will ask to create a new project and add this automatically under your own Expo account.

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/K-24-dec/Stellar-Escape.git
   cd Stellar-Escape
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npx expo start
   ```

4. **Run the app**
   - Open the Expo Go app on your phone.
   - Scan the QR code shown in the terminal or browser.
   - The app will load on your device.
   - You can also press `a` to open on an Android emulator, or `i` for an iOS simulator.

## 📦 Building for Android

This project uses EAS Build to generate installable Android files.

Generate an APK (for direct install / testing):
```bash
eas build -p android --profile preview
```

Generate an AAB (for Google Play Store submission):
```bash
eas build -p android --profile production
```

## 📁 Project Structure

```
Stellar-Escape/
├── App.js              # Main game logic and UI
├── assets/             # App icon and splash assets
├── app.json            # Expo configuration
├── eas.json            # EAS build configuration
├── package.json        # Dependencies and scripts
└── README.md
```

## 🎯 How to Play

1. Tap **Start Game**.
2. Use **Move Left** and **Move Right** to steer your ship.
3. Dodge the falling asteroids.
4. Survive as long as you can and beat your high score!
5. Tap **Restart** after a Game Over to play again.

## 🗺️ Roadmap / Future Improvements

- Increasing difficulty (asteroid speed ramps up over time)
- Multiple asteroids on screen at once
- Sound effects and background music
- Power-ups and shields
- Global leaderboard

## 📄 License

This project is licensed under the MIT License — see the LICENSE file for details.

## 👤 Author

**Karthik Kondapalli**
GitHub: [@K-24-dec](https://github.com/K-24-dec) — [Stellar-Escape repo](https://github.com/K-24-dec/Stellar-Escape)

## 🙏 Credits

Built during the *Build & Publish an Android Game with AI* workshop, based on the workshop's Space Escape Runner reference project structure, and personalized as **Stellar Escape**.
