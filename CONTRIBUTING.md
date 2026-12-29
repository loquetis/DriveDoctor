# Contributing to DriveDoctor

Thanks for helping improve DriveDoctor, a Windows drive-health checker that runs locally.

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report bugs or suggest features

Use [GitHub Issues](https://github.com/loquetis/DriveDoctor/issues):

- **Bugs:** open a [bug report](https://github.com/loquetis/DriveDoctor/issues/new?template=bug_report.yml). Include the DriveDoctor version, Windows version, whether you ran as administrator, steps to reproduce, expected vs actual behavior, and logs or screenshots if you have them.
- **Features:** open a [feature request](https://github.com/loquetis/DriveDoctor/issues/new?template=feature_request.yml). Describe the problem and the change you want.

Do **not** open a public issue for a security problem. See [SECURITY.md](SECURITY.md).

Logs from a packaged or source run are written to `%APPDATA%\DriveDoctor\drivedoctor.log`. History lives in `%APPDATA%\DriveDoctor\drivedoctor.db`. You can override the data folder with the `DRIVEDOCTOR_DATA` environment variable.

## Development workflow

1. Fork [loquetis/DriveDoctor](https://github.com/loquetis/DriveDoctor).
2. Create a branch from `main` for your change.
3. Make the change and run the tests below.
4. Open a pull request against `main` and fill in the pull request template.

Keep pull requests focused. Explain what changed and how you tested it.

## Run from source

DriveDoctor is a Windows app. It uses the Python standard library only (no `pip install` for the app itself). On Windows it opens a private Microsoft Edge app window.

From the repository root:

```text
python launcher.py
```

Optional flags:

```text
python launcher.py --port 8770
python launcher.py --no-window
```

The local server listens on `127.0.0.1` only. The default port is `8770`; override it with `--port` or the `DRIVEDOCTOR_PORT` environment variable.

Reading full SMART data on Windows requires administrator rights. Without elevation the app still lists drives using Windows health status.

## Tests

From the repository root:

```text
python tests/test_engine.py
python tests/test_should_exit.py
python tests/uitest.py
```

- `tests/test_engine.py` uses canned smartctl/PowerShell fixtures (ATA, NVMe, failing, USB).
- `tests/test_should_exit.py` checks launcher exit behavior.
- `tests/uitest.py` starts the app with fixture data and drives the UI. It needs Playwright and Chrome (`playwright` Python package). The comment in that file shows one way to invoke it.

## Build the Windows executable

On Windows, with PyInstaller available:

```text
pyinstaller --noconfirm --clean DriveDoctor.spec
```

`build.ps1` creates or reuses a local virtualenv, installs PyInstaller if needed, and writes `dist\DriveDoctor.exe`:

```text
powershell -File build.ps1
```

The packaged exe bundles the web UI and unmodified smartmontools (`smartctl`) as a separate binary. See the README for how that binary is used.

## Coding style

Match the surrounding code:

- **Python:** standard library only in the app; 4-space indent in the main modules.
- **JavaScript:** `"use strict"` IIFEs. Build DOM with `Kit.el` and text content. Do not use `innerHTML`.
- **Safety:** the server stays on localhost, POST requests need the per-launch token, and device names are validated before they reach smartctl. Keep the app read-only except the confirmed short self-test.
