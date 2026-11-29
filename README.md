
# Twisted Cooldown Tracker

![Version](https://img.shields.io/badge/Prototype-v0.5.2-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)
![Python](https://img.shields.io/badge/Python-3.12-3776AB)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

A free, open-source, customizable cooldown overlay for **Dandy's World**, designed primarily for distractors.

Twisted Cooldown Tracker helps players keep track of Twisted ability cooldowns without having to mentally count the seconds during gameplay.

Originally developed as a personal utility, this project is now publicly available for anyone who may find it useful. ♡

## Download

**Current Version: Prototype V0.5.2**

[Download the current version](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases/tag/v0.5.2)

[View all versions and changelogs](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases)

> **Important:** This application is currently in prototype development. Bugs, inaccurate timings, and compatibility issues may be present.

---

## Features

### Cooldown Tracking

- Six independent cooldown timers.
- Individually adjustable cooldown durations.
- Configurable attack intervals.
- Automatic cooldown repetition.
- Independent Start, Reset, and Stop controls.
- Countdown displays with depleting progress bars.
- Visual warnings before cooldowns expire.
- A dedicated slowness indicator for Twisted Vee.

### Overlay

- Always-on-top timer display.
- Click-through functionality to avoid interfering with gameplay.
- Color-coded timer cards.
- Automatic compact stacking of active timers.
- Automatic scaling when timers exceed the available screen height.
- Adjustable overlay size and screen position.

### Customization

- Independently adjustable normal, warning, and slowness background opacity.
- Customizable warning duration.
- Customizable slowness duration.
- Custom font importing (TTF, OTF, and TTC).
- Automatic font resizing.
- Duplicate font detection.
- Live appearance preview.
- Editable global keyboard shortcuts.
- Automatically saved user settings.

---

## Supported Twisteds

| Twisted | Default Cooldown | Default Attack Interval |
| :--- | :---: | :---: |
| Goob | 10s | 1s* |
| Scraps | 12s | 1s* |
| Gigi | 12s | 1s* |
| Sprout | 10s | 1s* |
| Vee — Singular Pop-up | 10s | N/A |
| Vee — Global Pop-ups | 45s | N/A |

*Attack interval defaults are currently placeholders and may not accurately reflect in-game attack durations.*

All cooldowns and applicable attack intervals can be adjusted through the settings.

### Twisted Vee

Twisted Vee has two independent timers due to the different conditions of her abilities.

**Global Pop-ups**

- Activate this timer when the floor begins.
- Repeats every 45 seconds.
- Continues independently of Vee's chase status.
- Manually stop or reset when the floor ends.

**Singular Pop-ups**

- Activate this timer when Vee spots you.
- Repeats every 10 seconds while being chased.
- Displays a yellow background during the first five seconds to represent the slowness effect.
- Manually stop when the chase ends.

Both timers can run simultaneously.

---

## Installation

### Requirements

- Windows PC or laptop.
- Python 3.12 recommended.
- PySide6.
- Pygame.

No programming experience is required!

### Step 1 — Install Python

Download Python from the official website:

https://www.python.org/downloads/

Python 3.12 is recommended for compatibility.

During installation, enable the option labeled:

**Add Python to PATH**

Complete the installation before continuing.

### Step 2 — Install the Required Libraries

Open Command Prompt on your computer.

You can do this by pressing `Windows + R`, typing `cmd`, and pressing Enter.

Enter the following command:

```bash
py -3.12 -m pip install PySide6 pygame
```

Wait for both libraries to finish installing.

If you are using a different compatible Python version, change `-3.12` to match your installed version.

You do not need to install these libraries again for every tracker update.

### Step 3 — Download the Tracker

1. Open the [Releases page](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases).
2. Select the version you want to download.
3. Expand the **Assets** section.
4. Download the tracker file.
5. Extract it if it is provided as a ZIP archive.
6. Place the Python file in a dedicated folder.

It is recommended to keep the tracker in its own folder because the application automatically creates a settings file and a custom fonts folder.

### Step 4 — Launch the Tracker

Open your tracker folder.

Click the address bar at the top of File Explorer, type `cmd`, and press Enter.

For Prototype V0.5.2, run:

```bash
py -3.12 tracker_0.5.2.py
```

Replace the filename in the command if you downloaded a different version.

The tracker settings window should now appear.

---

## Default Keybinds

| Timer | Start / Reset | Stop |
| :--- | :---: | :---: |
| Goob | F9 | Shift + F9 |
| Scraps | F10 | Shift + F10 |
| Gigi | F11 | Shift + F11 |
| Sprout | F12 | Shift + F12 |
| Vee — Singular | F7 | Shift + F7 |
| Vee — Global | F8 | Shift + F8 |

All keybinds can be changed through the **Keybinds** tab.

The tracker uses global keyboard shortcuts, allowing timers to be controlled while another application is focused.

**Note:** The tracker does not block these keypresses from reaching other applications. If a default shortcut conflicts with Roblox or another program, change it in the settings.

---

## How to Use

1. Launch the tracker before entering a game.
2. Adjust your cooldowns, appearance, and keybinds as desired.
3. Enable automatic cooldown repetition if needed.
4. Start the appropriate timer when its corresponding ability occurs or its cooldown begins.
5. Reset the timer whenever it needs to be resynchronized.
6. Stop the timer when it is no longer needed.

Multiple timers can operate simultaneously without resetting or interrupting one another.

The overlay is only visible while at least one timer is active.

---

## Settings

The application is organized into three settings tabs.

### Timers

Configure individual cooldown durations, attack intervals, automatic repetition, and manual timer controls.

### Appearance

Customize the visual appearance of the overlay, including:

- Overlay size.
- Screen position.
- Custom fonts.
- Warning duration.
- Background opacity.

Default background opacity values as of V0.5.2:

| Background Type | Default Opacity |
| :--- | :---: |
| Normal | 90% |
| Warning | 75% |
| Slowness | 25% |

Lower opacity allows more of the game interface to remain visible beneath the overlay.

Timer text, outlines, and progress bars remain visible independently of background opacity.

### Keybinds

Change the Start / Reset and Stop shortcuts for every supported timer.

Controller diagnostics are also available in this tab. Full controller bindings are still in development.

---

## Custom Fonts

The tracker supports importing custom font files without requiring them to be installed into Windows.

Supported formats:

- `.ttf`
- `.otf`
- `.ttc`

To import a font:

1. Open the Appearance tab.
2. Select **Import font**.
3. Choose your preferred font file.
4. Check the live appearance preview.

Imported fonts are stored in the application's local `fonts` folder.

Identical fonts are automatically detected to prevent unnecessary duplicate copies.

Custom fonts affect the tracker overlay, not the game itself.

---

## Updating the Tracker

To update to a newer version:

1. Download the desired version from the Releases page.
2. Close the currently running tracker.
3. Place the new Python file in your existing tracker folder.
4. Launch the new version.

Keep your existing `settings.json` file and `fonts` folder to retain your saved preferences and imported fonts.

Previously saved preferences may override new default settings introduced in an update.

---

## Troubleshooting

### ModuleNotFoundError: No module named 'PySide6'

Run:

```bash
py -3.12 -m pip install PySide6
```

### ModuleNotFoundError: No module named 'pygame'

Run:

```bash
py -3.12 -m pip install pygame
```

### Python is not recognized

Ensure Python is installed correctly.

You can check your installation by running:

```bash
py --version
```

To view installed Python versions, run:

```bash
py -0p
```

Make sure the interpreter used to launch the tracker is the same interpreter into which you installed the required libraries.

### The overlay is not visible

- Make sure at least one timer is active.
- Try starting a timer directly from the settings window.
- Check the overlay size and position settings.
- Try running Roblox in windowed mode.

### A keybind interferes with gameplay

Open the Keybinds tab and assign a different shortcut.

### My opacity settings did not change after updating

Existing saved preferences are retained between versions. Adjust the opacity values manually in the Appearance tab.

---

## Planned Features

- [ ] Full controller keybind support.
- [ ] Standalone Windows executable.
- [ ] Simplified installation.
- [ ] Additional Twisted support where applicable.
- [ ] More accurate default attack interval timings.
- [ ] Further customization options.
- [ ] General bug fixes and optimization.

Planned features are subject to change and do not have guaranteed release dates.

---

## Known Limitations

- Currently intended for Windows only.
- Timers require manual activation and synchronization.
- The application does not automatically detect Twisteds, attacks, chases, or floor transitions.
- Controller input is currently diagnostic only.
- Some default timings are placeholders.
- Compatibility with every screen configuration and display mode has not been tested.
- Python and the required libraries must currently be installed separately.

---

## Feedback and Contributions

Feedback is welcome!

If you encounter a bug, have a feature suggestion, or know more accurate cooldown or attack interval timings, feel free to open an issue.

[Report a Bug or Suggest a Feature](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/issues)

When reporting a bug, please include:

- Tracker version.
- Windows version.
- A description of the problem.
- Steps to reproduce the problem.
- Screenshots or error messages, if applicable.

Community contributions are welcome, but this is a personal project developed in my own time.

Updates may be irregular.

---

## License

This project is released under the [MIT License](LICENSE).

You are welcome to use, modify, and redistribute the application in accordance with the license.

Third-party fonts and libraries remain subject to their respective licenses.

---

## Disclaimer

Twisted Cooldown Tracker is an unofficial, fan-made utility and is not affiliated with Roblox, Dandy's World, or its developers.

The application functions as a manually operated external timer overlay. It does not read game memory, inject code, modify game files, or automate gameplay.

This software is currently in prototype development. Features, timings, and functionality are subject to change. Users are responsible for ensuring their use of the application complies with applicable game and platform rules.

---

Thank you for checking out Twisted Cooldown Tracker!

If you find this project helpful, consider giving the repository a star. ♡

Made with care for the Dandy's World community.
