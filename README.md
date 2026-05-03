# Sol Siege Bot

Bot for Sol Siege browser game with OCR for captcha solving.

## Features

- Logs stored in localStorage (not console)
- Random click positions
- Auto equipment management based on wave number
- Tesseract.js for captcha solving
- Random delays between actions
- State saved in localStorage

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

Bot monitors game stats (Floor, Room, Wave) and:
- Opens inventory
- Clicks "EQUIP BEST" or selects worst Lv.0 items based on wave
- Handles equipment buttons with delays
- Logs actions to localStorage

## Technical Details

- OCR: Tesseract.js (embedded as Base64)
- Click simulation with random offsets
- 3-3.5 second intervals with jitter
- localStorage for logs and state
- No console output during operation

## Stack

- Vanilla JavaScript
- Tesseract.js (OCR)
- DOM API
- localStorage API

## Disclaimer

For educational purposes. Use at your own risk.
