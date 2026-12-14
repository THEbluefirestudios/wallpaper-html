<img width=100% height=auto alt="readme-banner" src="https://github.com/user-attachments/assets/fc465efe-bd1e-4829-bf9d-86862d690e50" />


<div align="center">
  
  [![Stars](https://img.shields.io/github/stars/THEbluefirestudios/wallpaper-html?style=flat&logo=github&logoColor=white)](https://github.com/THEbluefirestudios/wallpaper-html/stargazers)
  [![Issues](https://img.shields.io/github/issues/THEbluefirestudios/wallpaper-html?logo=github&logoColor=white)](https://github.com/THEbluefirestudios/wallpaper-html/issues)
  [![Latest Release](https://img.shields.io/github/v/release/THEbluefirestudios/wallpaper-html?logo=github&logoColor=white)](https://github.com/THEbluefirestudios/wallpaper-html/releases/latest)
  [![Downloads](https://img.shields.io/github/downloads/THEbluefirestudios/wallpaper-html/total?logo=github&logoColor=white)](https://github.com/THEbluefirestudios/wallpaper-html/releases)
  ![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij4gPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIgLz4gPHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTIuNzUgNy4xODlWMi44NjVjMC0uMTAyIDAtLjExNS4xMTUtLjExNWg4LjYyMmMuMTI4IDAgLjE0IDAgLjE0LjEyOFYxMS41YzAgLjEyOCAwIC4xMjgtLjE0LjEyOEgyLjg2NWMtLjEwMiAwLS4xMTUgMC0uMTE1LS4xMTZ6TTcuMTg5IDIxLjI1SDIuODY1Yy0uMTAyIDAtLjExNSAwLS4xMTUtLjExNlYxMi41OWMwLS4xMjggMC0uMTI4LjEyOC0uMTI4aDguNjM1Yy4xMDIgMCAuMTE1IDAgLjExNS4xMTV2OC41N2MwIC4wOSAwIC4xMDMtLjExNi4xMDN6TTIxLjI1IDcuMTg5djQuMzFjMCAuMTE2IDAgLjExNi0uMTE2LjExNmgtOC41NTdjLS4xMDIgMC0uMTI4IDAtLjEyOC0uMTE1VjIuODY1YzAtLjA5IDAtLjEwMi4xMTUtLjEwMmg4LjQ4Yy4yMDYgMCAuMjA2IDAgLjIwNi4yMDV6bS04Ljc2MyA5LjY2MXYtNC4yNzNjMC0uMDkgMC0uMTE1LjEwMy0uMDloOC42MjFjLjAyNiAwIDAgLjA5IDAgLjE0MnY4LjUxOGEuMDYuMDYgMCAwIDEtLjAxNy4wNmEuMDYuMDYgMCAwIDEtLjA2LjAxN0gxMi41NHMtLjA5IDAtLjA3Ny0uMDlWMTYuODV6IiAvPiA8L3N2Zz4%3D)

---

<img width=90% height=auto alt="readme-banner" src="https://github.com/THEbluefirestudios/wallpaperhtml/blob/main/main.png?raw=true" />

</div>

---

## Introduction:

Wallpaper.html is a free and open source wallpaper app, made for Windows 10 and 11, that lets users set custom `.html.` files as wallpapers, making it easy to create and set custom, live wallpapers. We also have a [webpage](https://wallpaper-html.github.io/) with a store where users can upload wallpapers for free as well as read documentation for creation of wallpapers.
For more info read the [documentation here](https://wallpaper-html.github.io/docs/getting-started). It contains information on how to create a wallpaper, how to optimize it, troubleshoot it, and upload it.



## Features:

> [!WARNING]  
> Wallpaper.html does NOT support multi-monitor setups yet!

- A clean desktop app with a fluent-like design style
- 6 BEAUTIFUL built-in wallpapers and ability to add more
- Built-in optimizations like pausing wallpaper on fullscreen
- System tray integration and startup on Windows boot
- A website with comprehensive docs, and a free community wallpaper store (webpage [here!](https://wallpaper-html.github.io/))
- Javascript Host API for interactability between the wallpaper and the mouse.



## How to install?

- Its simple: Grab the latest release `.zip` binary from the [github releases](https://github.com/THEbluefirestudios/wallpaper-html/releases) page:
<img width="1205" height="486" alt="image" src="https://github.com/user-attachments/assets/ca2c760b-b90f-4a0a-931e-e4fdcc3908f0" />

- Extract the file to a location like your user folder or desktop, do not keep it in downloads.
- Open the `Wallpaper.html.exe` present at the root of the directory
- Enjoy!

## Dependencies

None, its a binary, I packaged everything :)


## FAQ:

- **I closed the window and now where did the app go?**

   It is in the system tray. Right click the icon to open the app again or quit completely.
  
- **Can I set _any_ `.html` file as a wallpaper?**
  
   Not exactly, it needs to e in a folder with a specific structure and rules, they are pretty simple,
   so it will take at most 5 minutes to adapt any `.html` file to be compatible, for more info, read the [docs](https://wallpaper-html.github.io/docs/getting-started)!

- **Why are multi-monitor setups not supported?**
  
   Wallpaper.html uses `pyautogui` for detecting mouse position, and most importantly, display resolution, where they only report the resolution of the main monitor, and other monitors are invisible, so yeah, that is the reason.

- **Will this consume more power or drain my battery?**

  I mean, they are technically websites, so they will cost something, but it also heavily depends on the wallpaper you are using, a simple, optimised wallpaper will barely affect battery-life, whereas an advanced `three.js` or WebGL scene will take a toll on your computer.
  
- **Is it safe to run wallpapers found online?**

  If its on the official store, yes! I review each wallpaper before approving and adding it to the store, but of it is from elsewhere, treat it like batchscripts found in the wild, read every line of code carefully before using.

- **How do I get a wallpaper on the store?**

  That is a questions the docs answer, read them [here](https://wallpaper-html.github.io/docs/getting-started).

## Credits:

- Claude, for a bit of help with creating a few things, minimal use, though.

- [Coral](https://coral.hackclub.com) for hosting this project on their YSWS!

- [@Nestaeric on Sketchfab](https://sketchfab.com/Nestaeric) for the free Saturn 3D model, as seen in the wallpaper, download the model [here](https://sketchfab.com/3d-models/saturn-c09a1970148c43ad99db134a9d6d00b5)!

- [@vecarz on Sketchfab](https://sketchfab.com/heynic) for the free Laferrari model model, as seen in the wallpaper, download the model [here]([https://sketchfab.com/3d-models/saturn-c09a1970148c43ad99db134a9d6d00b5](https://sketchfab.com/3d-models/ferrari-laferrari-wwwvecarzcom-979f7085012e4d6399f38de3f9c39012))!

## Gallery:


<img width="1919" height="1079" alt="Screenshot 2026-11-22 141614" src="https://github.com/user-attachments/assets/068925ba-c220-416d-acc8-28e5067fae08" />

<img width="1919" height="1079" alt="Screenshot 2026-11-12 153650" src="https://github.com/user-attachments/assets/1c22450e-c451-4213-97cb-37f3720c81ac" />

<img width="1915" height="1079" alt="Screenshot 2026-10-16 163431" src="https://github.com/user-attachments/assets/0e476dfd-9690-44af-b58e-f0456313d34b" />

<img width="1919" height="1079" alt="Screenshot 2026-11-13 144023" src="https://github.com/user-attachments/assets/11f99048-5749-4e2f-986a-6df213a109ca" />

