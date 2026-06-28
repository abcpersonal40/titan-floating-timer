# Titan Floating Timer

A Cordova/Capacitor Android app that displays a floating timer overlay on top of other apps.

## Features

- ⏱️ Always-on-top floating timer
- 🎨 Customizable green theme
- 🔒 Permission handling for "Display over other apps"
- 🚀 One-click settings navigation

## Requirements

- Android 6.0 (API 23) or higher
- Cordova or Capacitor CLI
- Node.js and npm

## Installation

1. Install dependencies:
```bash
npm install
```

2. Build the web assets:
```bash
npm run build
```

3. Add Android platform (if using Capacitor):
```bash
npx cap add android
```

4. Sync and run:
```bash
npx cap sync android
npx cap open android
```

## Usage

1. Open the app on your Android device
2. Click "Start Floating Timer"
3. If prompted, grant "Display over other apps" permission
4. The timer will appear as a floating overlay
5. Click "Stop Timer" to close the overlay

## Permissions Required

- **SYSTEM_ALERT_WINDOW** (Display over other apps): Required to show the floating timer overlay

## Project Structure

```
/workspace/
├── index.html          # Main app UI
├── overlay.html        # Floating timer overlay
├── www/                # Built web assets
│   └── index.html
├── package.json        # Dependencies and scripts
├── capacitor.config.json  # Capacitor configuration
└── README.md           # This file
```

## License

MIT
