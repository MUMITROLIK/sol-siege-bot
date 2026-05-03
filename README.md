# Sol Siege Bot

Automated bot for the Sol Siege browser game with built-in Tesseract OCR for captcha solving and stealth features.

## Features

- **Stealth Logging**: All logs stored in localStorage instead of console to avoid detection
- **Realistic Click Simulation**: Random click positions with full mouse event chain
- **Smart Equipment Management**: 
  - Auto-equips best items when Wave < 1940
  - Auto-equips worst Lv.0 locked items when Wave >= 2100
- **Built-in OCR**: Tesseract.js embedded as Base64 for captcha solving
- **Random Delays**: Jitter timing (±30%) to mimic human behavior
- **State Persistence**: Saves bot state in localStorage

## Installation

1. Open Sol Siege game in your browser
2. Open browser console (F12)
3. Copy and paste the entire `sol-siege-bot.js` content
4. Press Enter

## Usage

### Start Bot
```javascript
startBot()
```

### Stop Bot
```javascript
stopBot()
```

### Test Mode (with console output)
```javascript
runTest()
```

### View Logs
```javascript
readLogs()
```

### Clear Logs
```javascript
clearLogs()
```

## How It Works

The bot monitors game stats (Floor, Room, Wave) and automatically:
- Opens inventory
- Clicks "EQUIP BEST" or selects worst Lv.0 items based on Wave number
- Handles equipment buttons with realistic delays
- Logs all actions to localStorage for stealth

## Technical Details

- **OCR Engine**: Tesseract.js (embedded as Base64)
- **Click Simulation**: Full MouseEvent chain with random offsets
- **Timing**: 3-3.5 second intervals with random jitter
- **Storage**: localStorage for logs and state persistence
- **Detection Avoidance**: No console output during normal operation

## Stack

- Vanilla JavaScript
- Tesseract.js (OCR)
- DOM API
- localStorage API

## Disclaimer

This bot is for educational purposes only. Use at your own risk.
