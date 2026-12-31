# Twinkle

Festive lights for the Mac menu bar, with snow that settles on your windows, a visiting robin, a snowman, themes for other holidays, special-day balloons and a New Year's Eve fireworks show. It's an original app, drawn entirely in code, and it doesn't ask for any special permissions.

**Latest version: 1.6.0**

## Install

The quickest way: open **Terminal** (in Applications › Utilities), paste this line and press Return.

```
curl -fsSL https://raw.githubusercontent.com/Earl-Cran/twinkle-releases/main/install.sh | bash
```

It downloads the latest Twinkle, checks it, puts it in your Applications folder and opens it, with no security warning to click through. Running it again reinstalls the latest version. You can read exactly what it does in [`install.sh`](install.sh).

Or install it by hand:

1. Download **[Twinkle 1.6.0](https://github.com/Earl-Cran/twinkle-releases/raw/main/downloads/Twinkle-1.6.0.zip)** and unzip it.
2. Drag **Twinkle** into your Applications folder and open it.
3. macOS will block it the first time, because it isn't from the App Store or a registered developer. Go to **System Settings › Privacy & Security** and click **Open Anyway**.
4. If macOS says the app is damaged instead, run `xattr -cr /Applications/Twinkle.app` in Terminal and open it again.

It runs on any Mac, Apple silicon or Intel, with macOS 14 or newer. Once it's installed, Twinkle keeps itself up to date: when there's a new version it shows what's new, and one click installs it.

## What's new in 1.6.0

- **Notes, parties and goodnights.** Under Send Something Else in the menu: a note with the hearts, balloons and confetti for good news, or a moon and stars that puts the other Mac's lights to sleep for the night. Only your two Macs can read them.
- **Send a present.** Wrap a note to open on a day you choose. It waits on the other Mac, then sits in the corner of the screen to be unwrapped. You'll hear when it arrives and when it's opened.
- **Focus timer.** Start one from the menu and the bulbs go out one by one as it runs down, then sparkle when it's time for a break.
- **Countdowns.** Birthdays and anniversaries coming up show in the menu, and the number beside the icon can count down to them as well as to Christmas (Settings › Everyday).
- **Meeting reminders.** Switch them on in Settings › Everyday and the lights pulse gently a few minutes before anything in your calendar.
- **Video calls.** Twinkle steps aside while your camera is on, then comes back.
- **Lights along the Dock.** Switch them on in Settings › Lights. They follow the Dock as apps open and quit.
- **Snow on the Dock**, and raindrops on the glass when it's raining in your town, if you switch them on in Settings › Effects.
- **New bulbs:** four-leaf clovers, Easter eggs, ghosts and cocktails.
- **Sounds, if you like.** A chime when a twinkle arrives, and more for special moments. Switch them on in Settings › General.
- **Smoother and lighter.** Motion is smoother, gentler with Reduce Motion on, and easier on the battery, and twinkles appear on the screen you're using.
- **Seasonal touches** for later in the year: bats on Halloween night, Santa's sleigh on Christmas Eve and a Christmas morning greeting.
- **What's New** is now in the menu, and new installs get a short welcome tour.

---

This repository only holds the finished app. It's published here automatically each time there's a new version.
