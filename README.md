
# Twisted Cooldown Tracker

![Version](https://img.shields.io/badge/Prototype-v0.6.0-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)
![Standalone](https://img.shields.io/badge/Standalone-Available-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

A free, open-source, customizable cooldown overlay for **Dandy's World**, designed primarily for distractors.

Twisted Cooldown Tracker helps players keep track of Twisted ability cooldowns without having to mentally count the seconds during gameplay.

With customizable timers, players can also track additional Twisteds, abilities, and other gameplay events according to their individual needs.

Originally developed as a personal utility, this project is now publicly available for anyone who may find it useful. ♡

---

## Download

**Current Version: Prototype V0.6.0**

[Download the current version](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases/tag/v0.6.0)

[View all versions and changelogs](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases)

### Which file should I download?

| File | Purpose |
| :--- | :--- |
| TwistedTracker.exe | Recommended for regular players. |
| tracker_0.6.py | Python source code for developers. |
| BUILD_0.6.bat | Script for building the executable yourself. |

**Most users only need TwistedTracker.exe.**

> This application is currently in prototype development. Bugs, inaccurate timings, and compatibility issues may be present.

---

## Quick Installation

### Windows Executable — Recommended

**No coding experience or separate Python installation required!**

1. Open the [Releases page](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases).
2. Select the latest version.
3. Expand the Assets section.
4. Download `TwistedTracker.exe`.
5. Place the executable in a dedicated folder.
6. Double-click the executable to launch the tracker.

That's it!

The application automatically creates its settings file and custom fonts folder beside the executable.

### Windows Security Warning

Because this is an independently developed, unsigned application, Windows SmartScreen may display a security warning when launching it.

Only download the application from a source you trust. The Python source code is publicly available for inspection, and users may build the executable themselves if preferred.

### Compatibility Note

The standalone executable has been successfully built and tested on the development computer. Independent testing on a Windows computer without Python installed is still pending.

---

## Features

### Cooldown Tracking

- Six independent built-in cooldown timers.
- User-created custom timers.
- Individually adjustable cooldown durations.
- Optional, configurable attack intervals.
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
- Automatic scaling to accommodate multiple active timers.
- Adjustable overlay size and screen position.

### Customization

- Custom timer names and colors.
- Preset colors, hex color input, and a color picker.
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

## Built-in Timers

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

## Custom Timers

Introduced in Prototype V0.6.0.

Not every player struggles with the same Twisteds or abilities. Custom timers allow you to personalize the tracker according to your own gameplay needs.

You are not limited to the six built-in timers.

### Creating a Custom Timer

1. Open the Custom Timers tab.
2. Add a new timer.
3. Enter your preferred timer name.
4. Choose a color.
5. Set the cooldown duration.
6. Enable and configure an attack interval if needed.
7. Choose whether the timer should automatically repeat.
8. Assign Start / Reset and Stop keybinds if desired.

Your custom timers are automatically saved between application launches.

### Customization Options

| Setting | Description |
| :--- | :--- |
| Name | The name displayed on the overlay. |
| Color | The color of the timer name, outline, and progress bar. |
| Cooldown | The main countdown duration. |
| Attack Interval | An optional secondary countdown between cooldowns. |
| Repeat | Whether the timer automatically restarts. |
| Start / Reset | An optional global keyboard shortcut. |
| Stop | An optional global keyboard shortcut. |

### Choosing a Color

Custom timers support:

- Basic preset colors.
- Custom hexadecimal color codes.
- A full color picker.

Example hexadecimal colors:

| Color | Hex Code |
| :--- | :--- |
| Red | `#EF4444` |
| Orange | `#F59E42` |
| Yellow | `#F4D34E` |
| Green | `#65C98A` |
| Teal | `#35C9CF` |
| Blue | `#5599FF` |
| Purple | `#A879EF` |
| Pink | `#E752A0` |
| White | `#FFFFFF` |

### Timer Behavior

Custom timers can operate in three ways:

**Single Countdown**

Counts down once and stops automatically.

**Repeating Countdown**

Automatically restarts whenever the cooldown expires.

**Repeating Countdown with Attack Interval**

Alternates between the cooldown and a configurable attack interval.

For example, a 10-second cooldown with a 1-second attack interval produces an 11-second repeating cycle.

### Additional Information

- Custom timers can operate alongside built-in timers.
- Custom timers have independent repetition settings.
- New custom timers do not have assigned keybinds by default.
- Duplicate keybinds are prevented.
- Custom timers can be renamed, edited, or deleted.
- Deleting an active timer removes it from the overlay.
- The Custom Timers tab scrolls to accommodate larger timer collections.
- Standard red cooldown warnings apply to custom timers.
- The yellow slowness indicator remains exclusive to Twisted Vee's Singular Pop-up timer.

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

Built-in timer keybinds can be changed through the Keybinds tab.

Custom timer keybinds can be configured through the Custom Timers tab.

The tracker uses global keyboard shortcuts, allowing timers to be controlled while another application is focused.

**Note:** The tracker does not block these keypresses from reaching other applications. If a shortcut conflicts with Roblox or another program, change it in the settings.

---

## How to Use

1. Launch the tracker before entering a game.
2. Adjust your cooldowns, appearance, and keybinds as desired.
3. Create any additional custom timers you need.
4. Enable automatic cooldown repetition where appropriate.
5. Start the appropriate timer when its corresponding ability occurs or its cooldown begins.
6. Reset the timer whenever it needs to be resynchronized.
7. Stop the timer when it is no longer needed.

Multiple timers can operate simultaneously without resetting or interrupting one another.

The overlay is only visible while at least one timer is active.

---

## Settings

The application is organized into four settings tabs.

### Timers

Configure built-in cooldown durations, attack intervals, automatic repetition, and manual timer controls.

The Clear All Timers button stops both built-in and custom timers.

### Appearance

Customize the visual appearance of the overlay, including:

- Overlay size.
- Screen position.
- Custom fonts.
- Warning duration.
- Normal background opacity.
- Warning background opacity.
- Slowness background opacity.
- Live appearance preview.

Default background opacity values:

| Background Type | Default Opacity |
| :--- | :---: |
| Normal | 0% |
| Warning | 75% |
| Slowness | 25% |

Lower opacity allows more of the game interface to remain visible beneath the overlay.

Timer text, outlines, and progress bars remain visible independently of background opacity.

### Keybinds

Change the Start / Reset and Stop shortcuts for the built-in timers.

Controller diagnostics are also available in this tab. Full controller bindings are still in development.

### Custom Timers

Create, customize, manage, and activate your own timers.

This tab includes custom timer names, colors, cooldowns, attack intervals, repetition settings, and keyboard shortcuts.

---

## Custom Fonts

The tracker supports importing custom font files without requiring them to be installed into Windows.

Supported formats:

- `.ttf`
- `.otf`
- `.ttc`

To import a font:

1. Open the Appearance tab.
2. Select Import font.
3. Choose your preferred font file.
4. Check the live appearance preview.

Imported fonts are stored in the application's local `fonts` folder.

Identical fonts are automatically detected to prevent unnecessary duplicate copies.

Custom fonts affect the tracker overlay, not the game itself.

---

## Application Files

The standalone application uses a simple, portable folder structure:

```text
Twisted Cooldown Tracker/
    TwistedTracker.exe
    settings.json
    fonts/
```

- `TwistedTracker.exe` is the application itself.
- `settings.json` stores your preferences, keybinds, and custom timers.
- `fonts/` contains imported custom fonts.

The settings file and fonts folder are created automatically.

You can move the application folder to another location or a flash drive while retaining your preferences.

The application should be stored somewhere it has permission to create and modify files.

---

## Updating the Tracker

### Standalone Executable

1. Download the newest executable from the Releases page.
2. Close the currently running tracker.
3. Replace the old executable with the new one.
4. Launch the updated application.

Keep your existing `settings.json` file and `fonts` folder to retain your preferences, custom timers, keybinds, and imported fonts.

Previously saved preferences may override new default settings introduced in an update.

### Updating from an Older Python Version

If you previously used the Python version:

1. Download the standalone executable.
2. Place it in the same folder as your existing tracker.
3. Keep your existing settings file and fonts folder.
4. Launch the executable.

Your existing compatible settings should be retained.

You may keep the older Python files as backups, but they are not required to run the executable.

---

## Python Source Installation

This section is intended for developers, advanced users, and users who prefer running the Python source directly.

**Regular executable users can skip this section entirely.**

### Requirements

- Windows PC or laptop.
- A compatible Python installation.
- PySide6.
- Pygame Community Edition (pygame-ce).

Prototype V0.6.0 was built using Python 3.15 (64-bit).

### Step 1 — Install Python

Download Python from the official website:

https://www.python.org/downloads/

Ensure Python is available through your terminal.

Check your installation:

```powershell
python --version
```

### Step 2 — Install Dependencies

Open Command Prompt or PowerShell and run:

```powershell
python -m pip install PySide6 pygame-ce
```

Pygame Community Edition uses the same `pygame` import name as standard Pygame.

Installing both Pygame editions into the same Python environment is not recommended.

### Step 3 — Download the Source

Download `tracker_0.6.py` from the Releases page and place it in a dedicated folder.

### Step 4 — Launch

Open a terminal in the tracker folder and run:

```powershell
python tracker_0.6.py
```

Replace the filename if you are using a different version.

---

## Building the Standalone Executable

For developers who want to compile the application themselves, a Windows build script is provided.

### Automatic Build

1. Download `tracker_0.6.py`.
2. Download `BUILD_0.6.bat`.
3. Place both files in the same folder.
4. Ensure a compatible Python installation is available.
5. Double-click `BUILD_0.6.bat`.
6. Wait for the build to complete.

The build script installs the required dependencies and uses PyInstaller to package the application.

The resulting executable will be located at:

```text
dist/TwistedTracker.exe
```

### Manual Build

Install the required dependencies:

```powershell
python -m pip install PySide6 pygame-ce pyinstaller
```

Build the executable:

```powershell
python -m PyInstaller --noconfirm --clean --onefile --windowed --name TwistedTracker tracker_0.6.py
```

The executable bundles the necessary Python runtime and libraries.

The generated build folder and specification file are not required to run the finished executable.

### Development Environment

Prototype V0.6.0 was successfully built using:

| Component | Version |
| :--- | :--- |
| Python | 3.15 (64-bit) |
| PySide6 | 6.12.0 |
| PyInstaller | 6.22.3 |
| Pygame | Community Edition |

Other compatible versions may also work.

---

## Troubleshooting

### The executable takes a moment to open

The standalone application bundles its dependencies into a single executable.

PyInstaller may need to extract bundled components temporarily during startup, so a short delay can be normal.

### My settings are not saving

- Ensure the application is stored in a writable folder.
- Avoid running it directly from a compressed archive.
- Check whether `settings.json` is being created beside the executable.
- Ensure the application has permission to modify its local files.

### The overlay is not visible

- Make sure at least one timer is active.
- Try starting a timer directly from the settings window.
- Check the overlay size and position settings.
- Try running Roblox in windowed mode.

### A keybind interferes with gameplay

Assign a different shortcut through the Keybinds or Custom Timers tab.

### My custom timer is not responding to keyboard input

New custom timers do not have assigned keybinds by default.

Assign the desired Start / Reset and Stop shortcuts in the Custom Timers tab.

### My opacity settings did not change after updating

Existing saved preferences are retained between versions.

Adjust the opacity values manually in the Appearance tab.

### Python reports a missing module

This only applies to users running the Python source.

Run:

```powershell
python -m pip install PySide6 pygame-ce
```

Make sure the interpreter used to launch the tracker is the same interpreter into which you installed the required libraries.

### The build script fails

Check that Python is available:

```powershell
python --version
```

Check that PyInstaller is installed:

```powershell
python -m PyInstaller --version
```

Ensure the build script and Python source file are located in the same folder.

If the problem persists, report the error through the Issues page.

---

## Development Roadmap

### Completed Milestones

- [x] Independent built-in cooldown timers.
- [x] Automatic cooldown repetition.
- [x] Configurable attack intervals.
- [x] Customizable global keyboard shortcuts.
- [x] Custom font importing.
- [x] Live appearance preview.
- [x] Independent background opacity controls.
- [x] Twisted Vee slowness indicator.
- [x] Standalone Windows executable.
- [x] Simplified installation.
- [x] User-created custom timers.
- [x] Custom timer names and colors.

### Planned Features

- [ ] Full controller keybind support.
- [ ] Additional status effect indicators.
- [ ] More accurate default attack interval timings.
- [ ] Further customization options.
- [ ] Broader Windows compatibility testing.
- [ ] General bug fixes and optimization.

Planned features are subject to change and do not have guaranteed release dates.

---

## Version History

| Version | Major Changes |
| :--- | :--- |
| V0.3 | Early cooldown overlay prototype. |
| V0.4 | Repeating timers, custom fonts, editable keybinds, and settings tabs. |
| V0.5 | Sprout, Vee's two timers, and slowness indicators. |
| V0.5.1 | Independent background opacity controls. |
| V0.5.2 | Adjusted default background opacity values. |
| V0.6.0 | Standalone executable, simplified installation, and custom timers. |

Detailed changelogs and previous versions are available on the [Releases page](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases).

---

## Known Limitations

- Currently intended for Windows only.
- Timers require manual activation and synchronization.
- The application does not automatically detect Twisteds, attacks, chases, or floor transitions.
- Controller input is currently diagnostic only.
- Some default timings are placeholders.
- Custom timers do not currently support additional status effect backgrounds.
- Compatibility with every screen configuration and display mode has not been tested.
- The executable has not yet been independently tested on a Windows computer without Python installed.
- The executable is unsigned and may trigger Windows security warnings.

---

## Feedback and Contributions

Feedback is welcome!

If you encounter a bug, have a feature suggestion, or know more accurate cooldown or attack interval timings, feel free to open an issue.

[Report a Bug or Suggest a Feature](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/issues)

When reporting a bug, please include:

- Tracker version.
- Windows version.
- Whether you are using the executable or Python source.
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
