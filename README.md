<div align="center">

# BGMI Gyro Sensitivity Studio

**Build a high-gyro sensitivity setup for BGMI and PUBG Mobile, tuned to your phone's FPS, then test it on a live recoil simulator.**

[![Live demo](https://img.shields.io/badge/Live_demo-open-ffb800?style=for-the-badge)](https://digi-garv.github.io/bgmi-gyro-sensitivity-studio/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

[![The studio after a test spray with the M416](https://github.com/user-attachments/assets/9a8b955a-d7b0-49cb-9086-df827a66e414)](https://digi-garv.github.io/bgmi-gyro-sensitivity-studio/)

</div>

## Features

- **Tuned to your FPS:** separate profiles for 30, 40, 60, 90 and 120 FPS.
- **Three playstyles:** Full Tilt Aggressive, Laser Beam Comp, and Marksman & Spray Hybrid.
- **Fits your device:** scales for compact phones, standard phones, gaming phones and tablets.
- **Live recoil simulator:** fire a 30-round spray with the M416, Beryl M762, AKM or UMP45 and watch the pattern form.
- **Every scope at a glance:** no scope, red dot, 2x, 3x, 4x, 6x and 8x side by side.
- **Hand tremor stabilizer:** softens the high-magnification scopes to reduce jitter.
- **Fine control:** adjust any value with sliders, across gyro ADS, gyro aim, camera, ADS and free look.
- **Two layouts:** a wide studio view for large screens and a fluid view for phones.
- **Easy to take with you:** copy the full list as text, or save the setup as a JSON file.

## How to use it

1. Open the [live demo](https://digi-garv.github.io/bgmi-gyro-sensitivity-studio/).
2. Pick your FPS, playstyle and device.
3. Hold the mouse on the simulator to fire a test spray, and adjust the sliders if you need to.
4. Open **Quick List** and enter the percentages in the game's sensitivity settings.

> [!NOTE]
> This is an unofficial tool. The share code on the page is a sample of the format and can't be imported into the game, so enter the percentages by hand.

## How the numbers are worked out

Each playstyle has a base value for every scope. The studio multiplies it by three factors and caps gyro values at 400%.

| Factor | Effect on gyro ADS |
| :-- | :-- |
| FPS | 30: +18%, 40: +10%, 60: no change, 90: -6%, 120: -12% |
| Device | Compact: +5%, standard: no change, gaming: -2%, tablet: -12% |
| Tremor stabilizer | -4% on 3x, 4x, 6x and 8x |

## Run it locally

There is nothing to install or build. The whole app is one HTML file.

```bash
git clone https://github.com/digi-garv/bgmi-gyro-sensitivity-studio.git
cd bgmi-gyro-sensitivity-studio
```

Then open `index.html` in a browser. It also works offline, with your system's fonts in place of the web fonts.

## Built with

HTML5, CSS3, the Canvas API for the simulator, and plain JavaScript with no libraries.

---

Made by [Garv Aggarwal](https://github.com/digi-garv)
