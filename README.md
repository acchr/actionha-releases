# ACtion Home Assistant Dashboard

Your Home Assistant dashboards on the TV and on Android: **Samsung** and **LG** TVs,
**Android TV**, **Fire TV Stick**, Android phones and tablets. Easy with the TV
remote and with touch. Free, no ads, no account.

- Finds your Home Assistant by itself, or type its address (also Nabu Casa or your own).
- Your dashboards and their cards: lights, heating, blinds, media, cameras, graphs,
  energy, maps, and many add-on cards (Mushroom and more).
- Cameras on the whole screen, a Photos page and a photo screensaver.

**No Home Assistant at hand?** On the first screen choose **"Try the demo"**: a
made-up home inside the app.

> ACtion is an independent app. It is not made by, or affiliated with, Home
> Assistant or the Open Home Foundation. You need your own Home Assistant.

## Download

The newest version is under **[Releases](../../releases/latest)**.

| Device | File |
|---|---|
| Android phone, tablet, Android TV, **Fire TV Stick** (Android 7.0 or newer; Fire OS 6 or newer) | `ACtionHADashboard-android.apk` |
| **LG** TV (webOS) | `ACtionHADashboard-lg.ipk` |
| **Samsung** TV (Tizen) | `ACtionHADashboard-samsung.wgt` |

## Install

### Android phone, tablet or Android TV

Open the `.apk` on the device and allow installing from that app when Android asks.

### Fire TV Stick

1. Install **Downloader** from the Amazon Appstore.
2. Fire TV **Settings → My Fire TV → Developer options → Install unknown apps**:
   turn it on for Downloader. (No "Developer options"? Settings → My Fire TV →
   About: press OK 7 times on the device's name.)
3. In Downloader type this address and install:
   `https://github.com/acchr/actionha-releases/releases/latest/download/ACtionHADashboard-android.apk`

### LG TV

LG allows apps from outside its store only in **Developer Mode**:

1. On the TV, install **Developer Mode** from the LG Content Store and sign in with
   a free LG developer account (webostv.developer.lge.com). Turn Dev Mode on; the TV
   restarts.
2. On a computer, install **[webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop)**,
   add the TV, and install `ACtionHADashboard-lg.ipk`.

Developer Mode lasts a limited time: open the Developer Mode app on the TV now and
then to extend it, or the TV removes the app.

### Samsung TV

Samsung TVs need the app signed for the TV itself. **[Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung)**
(Windows) does that for you:

1. On the TV: **Apps**, then type **1 2 3 4 5** on the remote, turn **Developer mode**
   on, enter your computer's IP address, and restart the TV.
2. On the computer: open Apps2Samsung, choose your TV, choose a custom `.wgt`:
   `ACtionHADashboard-samsung.wgt`, and install.

## Privacy

The app talks to your own Home Assistant. It has no ads and no tracking. Your
password is not kept: the TV makes its own token in Home Assistant, which you see
(and can delete) in your Home Assistant profile.

## Help

action@eco.cy
