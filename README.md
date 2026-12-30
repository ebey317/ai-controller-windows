# AI Controller — Windows

Windows companion to the desktop [AI Controller](https://github.com/ebey317/ai-controller) project. Control your Windows machine with an Xbox controller: push-to-talk voice dictation, on-screen keyboard, system tray launcher, and input injection.

## Status

Early builds. Core input pipeline and launcher are functional; CI smoke-tests launch the app and assert it stays alive for 20 seconds.

## Features

- **Controller input service** — reads Xbox controller state via XInput.
- **Input injection** — simulates keyboard and mouse input with documented Win32 APIs (`SendInput`).
- **On-screen keyboard** — floating keyboard window for controller-driven typing.
- **System tray host** — runs in the tray, launches settings and keyboard from the icon.
- **Voice dictation service** — push-to-talk microphone capture routed to a cloud STT provider (Groq).
- **Profile store** — saved controller-to-keyboard/mouse mappings.
- **Autostart service** — optional Windows login startup.
- **Settings window** — configure bindings and behavior.

## Project layout

```
AiController/
├── App.xaml                    # WPF application entry
├── TrayIconHost.cs             # System tray integration
├── Services/
│   ├── ControllerInputService.cs   # XInput polling
│   ├── InputInjector.cs            # SendInput wrapper
│   ├── VoiceDictationService.cs    # STT microphone path
│   ├── ProfileStore.cs             # persisted profiles
│   ├── AutostartService.cs         # startup registration
│   └── AppEnumerationService.cs    # running-app listing
├── Windows/
│   ├── LauncherWindow.xaml         # main launcher
│   ├── OnScreenKeyboardWindow.xaml # floating keyboard
│   └── SettingsWindow.xaml         # settings UI
├── Models/
│   └── ControllerModels.cs         # controller state models
└── Themes/
    └── AiControllerTheme.xaml      # shared WPF theme
```

## Requirements

- Windows 10/11
- .NET 8 or later
- Xbox controller (wired or wireless adapter)
- Groq API key for voice dictation (optional)

## Build

```bash
cd AiController
dotnet build
dotnet run
```

## CI

`.github/workflows/windows-build.yml` builds, runs `dotnet format`, and launches the app for a 20-second smoke test on every push.

## License

Copyright © 2026 Master AI (Elijah Wilkins). All rights reserved. See [LICENSE](LICENSE).

## Author

[Elijah Wilkins](https://github.com/ebey317) — companion to the Linux [AI Controller](https://github.com/ebey317/ai-controller).
