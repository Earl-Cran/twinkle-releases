# Twinkle

Festive lights for the Mac menu bar, with snow that settles on your windows, a visiting robin, a snowman, themes for other holidays, special-day balloons and a New Year's Eve fireworks show. It's an original app, drawn entirely in code, and it doesn't ask for any special permissions.

**Latest version: 1.5.0**

## Install

The quickest way: open **Terminal** (in Applications › Utilities), paste this line and press Return.

```
curl -fsSL https://raw.githubusercontent.com/Earl-Cran/twinkle-releases/main/install.sh | bash
```

It downloads the latest Twinkle, checks it, puts it in your Applications folder and opens it, with no security warning to click through. Running it again reinstalls the latest version. You can read exactly what it does in [`install.sh`](install.sh).

Or install it by hand:

1. Download **[Twinkle 1.5.0](https://github.com/Earl-Cran/twinkle-releases/raw/main/downloads/Twinkle-1.5.0.zip)** and unzip it.
2. Drag **Twinkle** into your Applications folder and open it.
3. macOS will block it the first time, because it isn't from the App Store or a registered developer. Go to **System Settings › Privacy & Security** and click **Open Anyway**.
4. If macOS says the app is damaged instead, run `xattr -cr /Applications/Twinkle.app` in Terminal and open it again.

It runs on any Mac, Apple silicon or Intel, with macOS 14 or newer. Once it's installed, Twinkle keeps itself up to date: when there's a new version it shows what's new, and one click installs it.

## What's new in 1.5.0

- **Shortcuts.** Twinkle's actions are in the Shortcuts app and Siri knows them: lights, snow, theme, colours, bulbs, pause and Send a Twinkle.
- **Desktop only.** Lights and snow can sit behind your windows, on the desktop only.
- **Pause.** Pause Twinkle from the menu for a while. It also steps aside by itself during full-screen films, games and slideshows.
- **New bulbs.** Hearts, snowflakes, pumpkins, Stars of David and the new year's digits, and each theme picks the bulbs that suit it.
- **Snowflake styles.** Crystals, stars, plates or a mix, and snow in the lights' colours.
- **Special days.** Add birthdays and anniversaries, and on the day balloons and confetti greet you. The dates never leave your Mac.
- **Seen, and Twinkle back.** You'll know when your twinkle has been seen, and a Twinkle back button sends one straight back.
- **Check for Updates** is now in the menu.

---

This repository only holds the finished app. It's published here automatically each time there's a new version.
