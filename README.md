
# Twisted Cooldown Tracker

![Version](https://img.shields.io/badge/Prototype-v0.6.0-blue)
![Windows](https://img.shields.io/badge/Windows-Supported-0078D6)
![Web](https://img.shields.io/badge/Web-Available-brightgreen)
![Mobile](https://img.shields.io/badge/Mobile-Web%20Edition-purple)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

A free, open-source, customizable cooldown tracker for **Dandy's World**, designed primarily for distractors.

Twisted Cooldown Tracker helps players keep track of Twisted ability cooldowns without having to mentally count the seconds during gameplay.

With customizable timers, players can also track additional Twisteds, abilities, and other gameplay events according to their individual needs.

Originally developed as a personal utility, this project is now publicly available for anyone who may find it useful. ♡

---

## Get Started

**Current Version: Prototype V0.6.0**

### Windows Edition

[![Download Windows Edition](https://img.shields.io/badge/Download-Windows%20Edition-0078D6?style=for-the-badge)](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases/tag/v0.6.0)

A standalone Windows application featuring an always-on-top, click-through overlay and customizable global keyboard shortcuts.

**Recommended for Windows players who want timers displayed directly over their game.**

### Web Edition

[![Launch Web Edition](https://img.shields.io/badge/Launch-Web%20Edition-65c98a?style=for-the-badge)](https://lavenderkiwibud-glitch.github.io/Twisted-Cooldown-Tracker/)

A browser-based timer dashboard designed for mobile, tablet, console companion devices, and other platforms.

**No downloads, installations, or additional software required.**

[View Web Edition Release](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases/tag/v0.6.0-web)

[View All Releases](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases)

> Both editions are currently in prototype development. Bugs, inaccurate timings, and compatibility issues may be present.

---

## Which Edition Should I Use?

| Feature | Windows Edition | Web Edition |
| :--- | :---: | :---: |
| Six built-in timers | Yes | Yes |
| Custom timers | Yes | Yes |
| Adjustable cooldowns | Yes | Yes |
| Attack intervals | Yes | Yes |
| Automatic repetition | Yes | Yes |
| Cooldown progress bars | Yes | Yes |
| Red cooldown warnings | Yes | Yes |
| Vee slowness indicator | Yes | Yes |
| Custom timer colors | Yes | Yes |
| Saved preferences | Yes | Yes |
| In-game overlay | Yes | No |
| Global keyboard shortcuts | Yes | No |
| Custom font importing | Yes | Planned |
| Independent background opacity | Yes | Planned |
| Touchscreen-oriented dashboard | No | Yes |
| Focus mode | No | Yes |
| Controller diagnostics | Yes | No |
| Full controller bindings | Planned | Not yet implemented |
| No installation required | Portable EXE | Browser |
| Offline functionality | Yes | Local HTML copy |
| Automatic hosted updates | No | Yes |

### Platform Recommendations

| Platform | Recommended Edition |
| :--- | :--- |
| Windows | Windows Edition |
| macOS | Web Edition |
| Linux | Web Edition |
| Android | Web Edition |
| iPhone | Web Edition |
| iPad | Web Edition |
| Xbox | Web Edition on a companion device |
| PlayStation | Web Edition on a companion device |

The Web Edition is designed for modern browsers. Compatibility across every listed platform has not yet been fully tested.

The Web Edition does not display timers over Roblox or other applications. Console and mobile players may need a separate device to view and operate their timers while playing.

---

## Installation — Windows Edition

### Standalone Executable (Recommended)

No coding experience or separate Python installation required!

1. Open the [Windows Edition release](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases/tag/v0.6.0).
2. Expand the Assets section.
3. Download `TwistedTracker.exe`.
4. Place the executable in a dedicated folder.
5. Double-click the executable to launch the tracker.

That's it!

The application automatically creates its settings file and custom fonts folder beside the executable.

### Available Files

| File | Purpose |
| :--- | :--- |
| TwistedTracker.exe | Recommended for regular players. |
| tracker_0.6.py | Python source code for developers. |
| BUILD_0.6.bat | Script for building the executable yourself. |

Most Windows users only need `TwistedTracker.exe`.

### Windows Security Warning

Because this is an independently developed, unsigned application, Windows SmartScreen may display a security warning when launching it.

Only download the application from a source you trust. The Python source code is publicly available for inspection, and users may build the executable themselves if preferred.

### Compatibility Note

The standalone executable has been successfully built and tested on the development computer.

Independent testing on a Windows computer without Python installed is still pending.

---

## Accessing the Web Edition

### Hosted Website (Recommended)

Simply visit:

**https://lavenderkiwibud-glitch.github.io/Twisted-Cooldown-Tracker/**

No Python, executable downloads, accounts, or additional software required.

The website is hosted using GitHub Pages.

### Local HTML Version

If you prefer to keep a local copy of the application:

1. Open the [Web Edition release](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases/tag/v0.6.0-web).
2. Download `TwistedTracker_Web_0.6.0.html` from the release assets.
3. Open the HTML file in a compatible web browser.

The downloadable HTML version contains the application code and can be used for local testing, development, or offline access in compatible browsers.

### Using the Web Edition as a Companion

The Web Edition is particularly useful for players who cannot run the Windows overlay.

For example:

- Play Dandy's World on Xbox while tracking cooldowns on a phone.
- Play on an iPad while tracking cooldowns on a separate device.
- Play on a computer while displaying timers on a second screen.
- Use a spare phone or tablet as a dedicated timer dashboard.

The tracker does not connect to your game or automatically detect gameplay events.

All timers must be manually activated and synchronized.

---

## Built-in Timers

Both editions include the following six timers:

| Twisted | Default Cooldown | Default Attack Interval |
| :--- | :---: | :---: |
| Goob | 10s | 1s* |
| Scraps | 12s | 1s* |
| Gigi | 12s | 1s* |
| Sprout | 10s | 1s* |
| Vee — Singular Pop-up | 10s | N/A |
| Vee — Global Pop-ups | 45s | N/A |

**\* Attack interval defaults are currently placeholders and may not accurately reflect in-game attack durations.**

Please adjust attack intervals as necessary during gameplay and testing.

All cooldowns and applicable attack intervals can be adjusted through the settings.

### Twisted Vee

Twisted Vee has two independent timers due to the different conditions of her abilities.

#### Global Pop-ups

- Activate this timer when the floor begins.
- Repeats every 45 seconds.
- Continues independently of Vee's chase status.
- Manually stop or reset when the floor ends.

#### Singular Pop-up

- Activate this timer when Vee spots you.
- Repeats every 10 seconds while being chased.
- Displays a yellow background during the first five seconds to represent the slowness effect.
- Manually stop when the chase ends.

Both timers can operate simultaneously.

---

## Timer Behavior

### Single Countdown

Counts down once and stops automatically.

### Repeating Countdown

Automatically restarts whenever the cooldown expires.

### Repeating Countdown with Attack Interval

Alternates between the cooldown and a configurable attack interval.

For example:

- Cooldown: 10 seconds.
- Attack interval: 1 second.
- Total repeating cycle: 11 seconds.

Attack intervals represent the additional time between cooldown cycles.

Timers can be manually reset whenever they need to be resynchronized.

Multiple timers can operate simultaneously without interrupting one another.

---

## Custom Timers

Introduced in Prototype V0.6.0 and available in both editions.

Not every player struggles with the same Twisteds or abilities. Custom timers allow you to personalize the tracker according to your own gameplay needs.

You are not limited to the six built-in timers.

### Customization Options

| Setting | Description |
| :--- | :--- |
| Name | The name displayed on the timer card. |
| Color | The timer's identifying color. |
| Cooldown | The main countdown duration. |
| Attack Interval | An optional secondary countdown between cooldowns. |
| Repeat | Whether the timer automatically restarts. |

The Windows Edition additionally supports individual global keyboard shortcuts for custom timers.

### Creating a Custom Timer

1. Open the application's settings.
2. Locate the custom timer controls.
3. Add a new timer.
4. Enter your preferred name.
5. Choose a color.
6. Set the cooldown duration.
7. Enable and configure an attack interval if needed.
8. Choose whether the timer should automatically repeat.

On Windows, you can also assign Start / Reset and Stop keyboard shortcuts.

Custom timers are saved locally between application launches or browser sessions, provided local storage remains available.

### Example Colors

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

### Additional Information

- Custom timers can operate alongside built-in timers.
- Custom timers can be edited or deleted.
- Standard red cooldown warnings apply to custom timers.
- Clear All stops both built-in and custom timers.
- The yellow slowness indicator currently remains exclusive to Twisted Vee's Singular Pop-up timer.

Custom status effect indicators are planned for a future update.

---

## Windows Edition — Features

### Overlay

- Always-on-top timer display.
- Click-through functionality to avoid interfering with gameplay.
- Color-coded timer cards.
- Automatic compact stacking of active timers.
- Automatic scaling to accommodate multiple active timers.
- Adjustable overlay size and screen position.
- Countdown displays with depleting progress bars.

The overlay is only visible while at least one timer is active.

### Appearance

- Custom font importing.
- Automatic font resizing.
- Duplicate font detection.
- Live appearance preview.
- Adjustable overlay scale.
- Customizable warning duration.
- Customizable slowness duration.
- Independent background opacity controls.

Default background opacity values:

| Background Type | Default Opacity |
| :--- | :---: |
| Normal | 0% |
| Warning | 75% |
| Slowness | 25% |

Timer text, outlines, and progress bars remain visible independently of background opacity.

### Default Keybinds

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

New custom timers do not have assigned keybinds by default.

The tracker uses global keyboard shortcuts, allowing timers to be controlled while another application is focused.

**Note:** The tracker does not block these keypresses from reaching other applications. If a shortcut conflicts with Roblox or another program, change it in the settings.

### Settings Tabs

The Windows Edition is organized into four settings tabs.

#### Timers

Configure built-in cooldown durations, attack intervals, automatic repetition, and manual timer controls.

#### Appearance

Customize the overlay's appearance, position, scale, opacity, fonts, and warning indicators.

#### Keybinds

Configure global keyboard shortcuts and access controller diagnostics.

Full controller bindings are still in development.

#### Custom Timers

Create, customize, manage, and activate your own timers.

This tab includes custom timer names, colors, cooldowns, attack intervals, repetition settings, and keyboard shortcuts.

---

## Windows Edition — Custom Fonts

The Windows Edition supports importing custom font files without requiring them to be installed into Windows.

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

Custom font support is planned for the Web Edition.

---

## Web Edition — Features

The Web Edition is designed around accessibility and touchscreen usability rather than an external desktop overlay.

### Timer Dashboard

- Independent timer cards.
- Large Start / Reset and Stop controls.
- Color-coded timers.
- Countdown progress bars.
- Red cooldown warning backgrounds.
- Yellow slowness indicator for Vee.
- Responsive layouts for different screen sizes.
- Focus mode.
- Clear All functionality.

### Settings

- Adjustable cooldown durations.
- Configurable attack intervals.
- Automatic repetition.
- Custom timer creation and deletion.
- Custom timer names and colors.
- Locally saved browser preferences.

### Browser Storage

The Web Edition stores preferences locally in the browser.

No account or cloud synchronization is required.

Please note:

- Settings are generally specific to the browser and device being used.
- Clearing website data may reset your preferences.
- Private browsing may prevent settings from being retained.
- Settings from the Windows Edition do not currently synchronize with the Web Edition.
- Local HTML copies and the hosted website may maintain separate settings.

### Mobile Browser Limitations

Mobile browsers may suspend or throttle background pages.

For the most reliable experience, keep the tracker visible and active on a companion device while playing.

The Web Edition cannot display an overlay over other applications or receive system-wide keyboard shortcuts.

---

## Saving and Updating — Windows Edition

The standalone application uses a portable folder structure:

```text
Twisted Cooldown Tracker/
    TwistedTracker.exe
    settings.json
    fonts/
```

- `TwistedTracker.exe` is the application itself.
- `settings.json` stores preferences, keybinds, and custom timers.
- `fonts/` contains imported custom fonts.

The settings file and fonts folder are created automatically.

You can move the application folder to another location or a flash drive while retaining your preferences.

The application should be stored somewhere it has permission to create and modify files.

### Updating the Executable

1. Download the newest executable from the Releases page.
2. Close the currently running tracker.
3. Replace the old executable with the new one.
4. Launch the updated application.

Keep your existing `settings.json` file and `fonts` folder to retain compatible preferences, custom timers, keybinds, and imported fonts.

Previously saved preferences may override new default settings introduced in an update.

### Updating from an Older Python Version

1. Download the standalone executable.
2. Place it in the same folder as your existing tracker.
3. Keep your existing settings file and fonts folder.
4. Launch the executable.

Your existing compatible settings should be retained.

Older Python files are not required to run the executable.

---

## Saving and Updating — Web Edition

### Hosted Website

Users of the hosted Web Edition do not need to manually download each update.

When a new version is deployed, simply reload the website to access it once the browser fetches the updated files.

Compatible locally saved preferences should remain available.

### Downloaded HTML Version

If you use a downloaded HTML copy, you will need to download the newer HTML file manually.

Depending on your browser and local file storage behavior, preferences may not automatically transfer between differently named HTML files.

Profile importing and exporting is planned for a future update.

---

## Python Source Installation

This section is intended for developers, advanced users, and users who prefer running the Windows Edition directly from Python source code.

**Regular Windows executable users and Web Edition users can skip this section entirely.**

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

Download `tracker_0.6.py` from the Windows Edition release and place it in a dedicated folder.

### Step 4 — Launch

Open a terminal in the tracker folder and run:

```powershell
python tracker_0.6.py
```

Replace the filename if you are using a different version.

---

## Building the Windows Executable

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

## Web Edition Development

The Web Edition is built using:

- HTML
- CSS
- JavaScript

No additional frameworks, Python packages, Node.js installation, or compilation are required for basic development.

The current Web Edition source code is located at:

[`docs/index.html`](docs/index.html)

HTML, CSS, and JavaScript are currently contained within a single file.

### Local Development

1. Download or clone the Web Edition source.
2. Open `index.html` in your preferred code editor.
3. Open the same file in a compatible web browser.
4. Edit the code and refresh the browser to test changes.

### Hosting

The official Web Edition is hosted using GitHub Pages.

The repository is configured to publish the `docs` folder from the `main` branch.

Updates to `docs/index.html` are deployed to the hosted website after GitHub Pages finishes building.

No executable build process is required for the Web Edition.

---

## Troubleshooting

### Windows Edition

#### The executable takes a moment to open

The standalone application bundles its dependencies into a single executable.

PyInstaller may need to extract bundled components temporarily during startup, so a short delay can be normal.

#### My settings are not saving

- Ensure the application is stored in a writable folder.
- Avoid running it directly from a compressed archive.
- Check whether `settings.json` is being created beside the executable.
- Ensure the application has permission to modify its local files.

#### The overlay is not visible

- Make sure at least one timer is active.
- Try starting a timer directly from the settings window.
- Check the overlay size and position settings.
- Try running Roblox in windowed mode.

#### A keybind interferes with gameplay

Assign a different shortcut through the Keybinds or Custom Timers tab.

#### My custom timer is not responding to keyboard input

New custom timers do not have assigned keybinds by default.

Assign the desired Start / Reset and Stop shortcuts in the Custom Timers tab.

#### My opacity settings did not change after updating

Existing saved preferences are retained between versions.

Adjust the opacity values manually in the Appearance tab.

#### Python reports a missing module

This only applies to users running the Python source.

Run:

```powershell
python -m pip install PySide6 pygame-ce
```

Make sure the interpreter used to launch the tracker is the same interpreter into which you installed the required libraries.

### Web Edition

#### The website is not loading

- Check your internet connection.
- Refresh the page.
- Try another modern browser.
- Check whether GitHub Pages is experiencing an outage.
- Try the downloadable HTML version if available.

#### The website is showing an older version

Refresh the page.

If necessary, perform a hard refresh or clear the browser's cached files for the website.

Avoid clearing saved website data unless you are willing to lose your preferences.

#### My settings disappeared

Check whether:

- You are using a different browser or device.
- You are using private browsing.
- Browser website data was recently cleared.
- You switched between the hosted website and a local HTML copy.

#### Timers behave unexpectedly when switching applications

Mobile browsers may suspend background pages.

Keep the tracker visible on a companion device for the most reliable experience.

#### Can I display the Web Edition over Roblox?

No.

The Web Edition is a browser-based dashboard, not an external system overlay.

Windows users who want an in-game overlay should use the Windows Edition.

---

## Development Roadmap

Both editions are currently in prototype development.

The goal is to establish most major features before the first stable V1.0.0 release, reducing the need for frequent mandatory updates afterward.

### Completed Milestones

- [x] Independent built-in cooldown timers.
- [x] Automatic cooldown repetition.
- [x] Configurable attack intervals.
- [x] Customizable Windows global keyboard shortcuts.
- [x] Windows custom font importing.
- [x] Windows live appearance preview.
- [x] Independent Windows background opacity controls.
- [x] Twisted Vee slowness indicator.
- [x] Standalone Windows executable.
- [x] Simplified Windows installation.
- [x] User-created custom timers.
- [x] Custom timer names and colors.
- [x] Browser-based Web Edition.
- [x] Touchscreen-friendly timer controls.
- [x] Responsive web layouts.
- [x] Locally saved web preferences.
- [x] GitHub Pages hosting.

### Planned — Windows Edition

- [ ] Full controller keybind support.
- [ ] Controller button combinations.
- [ ] Improved keybind management.
- [ ] Global utility shortcuts.
- [ ] System tray functionality.
- [ ] Additional overlay layouts.
- [ ] Multi-monitor improvements.
- [ ] Optional update notifications.
- [ ] Broader Windows compatibility testing.

### Planned — Web Edition

- [ ] Custom font importing.
- [ ] Independent background opacity controls.
- [ ] Additional appearance customization.
- [ ] Browser keyboard shortcuts.
- [ ] Optional audio alerts.
- [ ] Optional vibration alerts on supported devices.
- [ ] Screen wake lock on supported browsers.
- [ ] Progressive Web App (PWA) support.
- [ ] Home screen installation.
- [ ] Hosted offline functionality.
- [ ] Broader mobile and tablet compatibility testing.

### Planned — Both Editions

- [ ] Custom status effect indicators.
- [ ] More accurate default attack interval timings.
- [ ] Timer profile importing and exporting.
- [ ] Shared profile format between editions.
- [ ] Additional customization options.
- [ ] Settings compatibility improvements.
- [ ] General bug fixes and optimization.
- [ ] First stable V1.0.0 release.

Planned features are subject to change and do not have guaranteed release dates.

---

## Version History

| Version | Edition | Major Changes |
| :--- | :--- | :--- |
| V0.3 | Windows | Early cooldown overlay prototype. |
| V0.4 | Windows | Repeating timers, custom fonts, editable keybinds, and settings tabs. |
| V0.5 | Windows | Sprout, Vee's two timers, and slowness indicators. |
| V0.5.1 | Windows | Independent background opacity controls. |
| V0.5.2 | Windows | Adjusted default background opacity values. |
| V0.6.0 | Windows | Standalone executable, simplified installation, and custom timers. |
| V0.6.0 Web | Web | Initial browser-based edition with touchscreen controls and custom timers. |

Starting with Prototype V0.7.0, both editions are planned to receive updates through shared releases, with platform-specific changes documented separately.

Detailed changelogs and previous versions are available on the [Releases page](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/releases).

---

## Known Limitations

### Both Editions

- Timers require manual activation and synchronization.
- The application does not automatically detect Twisteds, attacks, chases, or floor transitions.
- Some default timings are placeholders.
- Custom timers do not currently support additional status effect backgrounds.
- Both editions remain in prototype development.

### Windows Edition

- Currently intended for Windows only.
- Controller input is currently diagnostic only.
- Compatibility with every screen configuration and display mode has not been tested.
- The executable has not yet been independently tested on a Windows computer without Python installed.
- The executable is unsigned and may trigger Windows security warnings.

### Web Edition

- Does not support an in-game overlay.
- Does not support system-wide keyboard shortcuts.
- Mobile browsers may suspend background pages.
- Browser storage may be cleared by the user or browser.
- Some Windows appearance customization features are not yet implemented.
- No automatic settings synchronization between devices or editions.
- Native Xbox and PlayStation applications are not currently available.
- Compatibility across all mobile devices and browsers has not been fully tested.

---

## Feedback and Contributions

Feedback is welcome!

If you encounter a bug, have a feature suggestion, or know more accurate cooldown or attack interval timings, feel free to open an issue.

[Report a Bug or Suggest a Feature](https://github.com/lavenderkiwibud-glitch/Twisted-Cooldown-Tracker/issues)

When reporting a bug, please include:

- Tracker version.
- Whether you are using the Windows Edition or Web Edition.
- Operating system and device.
- Browser and browser version, if using the Web Edition.
- Whether you are using the executable or Python source, if using the Windows Edition.
- A description of the problem.
- Steps to reproduce the problem.
- Screenshots or error messages, if applicable.

Community contributions are welcome, but this is a personal project developed in my own time.

Updates may be irregular.

---

## License

This project's original source code is released under the [MIT License](LICENSE).

You are welcome to use, modify, and redistribute the original application code in accordance with the license.

Third-party fonts, libraries, runtimes, and bundled dependencies remain subject to their respective licenses and redistribution requirements.

---

## Disclaimer

Twisted Cooldown Tracker is an unofficial, fan-made utility and is not affiliated with Roblox, Dandy's World, or its developers.

Both editions function as manually operated external timer utilities.

Neither edition reads game memory, injects code, modifies game files, or automates gameplay.

This software is currently in prototype development. Features, timings, and functionality are subject to change.

Users are responsible for ensuring their use of the application complies with applicable game and platform rules.

---

## Thank You!

Thank you for checking out Twisted Cooldown Tracker!

Whether you're using the Windows overlay or the Web Edition on a companion device, I hope this project makes your distracting experience a little easier.

If you find this project helpful, consider giving the repository a star. ♡

Made with care for the Dandy's World community.
