# SillyTavern Modern UI Theme

A modern, WhatsApp/Telegram-style UI theme for SillyTavern.

![Theme Preview](preview.png)

## Features

- 💬 **Message Bubbles** — Chat bubble style like WhatsApp/Telegram
- 🎨 **Glass Morphism** — Blur backdrop effects
- 🌙 **Deep Dark Theme** — Darker, more modern color palette
- ✨ **Smooth Animations** — Hover effects and transitions
- 📱 **Modern Inputs** — Rounded inputs with glowing focus states
- 🔘 **Modern Scrollbar** — Thin, subtle scrollbar

## Installation

1. Copy `public/css/modern-ui.css` to your SillyTavern installation:
   ```
   /path/to/SillyTavern/public/css/modern-ui.css
   ```

2. Add this line to your `public/index.html` **after** the existing `style.css` link:
   ```html
   <link rel="stylesheet" type="text/css" href="css/modern-ui.css">
   ```

3. Restart SillyTavern

## Usage

The theme is applied automatically. No additional configuration needed.

## Customization

Edit `modern-ui.css` to change colors:
- `--SmartThemeBotMesBlurTintColor` — Bot message background
- `--SmartThemeUserMesBlurTintColor` — User message background  
- `#0f0f12` — Page background

## Credits

- Theme by Çiko
- Inspired by WhatsApp/Telegram modern chat interfaces
