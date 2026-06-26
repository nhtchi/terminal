# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This repo holds the source for **Windows Terminal**, the **Windows Console host** (`conhost.exe`), and the shared components between them. The console host code here is the actual source from which the `conhost.exe` shipped in Windows is built, so changes may be re-incorporated into Windows itself — treat correctness and back-compat with the same rigor.

## Building & Testing

The solution is `OpenConsole.slnx`. It does **not** build for "Any CPU" — use `x64` or `x86` (it's C++, not C#). Configurations are `Debug`, `Release`, and `AuditMode` (extra CppCoreCheck static analysis).

Restore submodules before a first build: `git submodule update --init --recursive`.

**PowerShell (preferred):**
```powershell
Import-Module .\tools\OpenConsole.psm1
Set-MsBuildDevEnvironment          # sets up MSBuild env; needed once per session
Invoke-OpenConsoleBuild            # build the solution (accepts msbuild args)
Invoke-OpenConsoleTests            # run tests (unit by default; -? for options)
Invoke-CodeFormat                  # clang-format all C++ to match house style
Start-OpenConsole / Debug-OpenConsole
```

**Cmd:** run `.\tools\razzle.cmd` first to set up the dev environment, then use the convenience scripts: `bcz` (clean build), `bz`/`bx` (build), `runut.cmd` (unit tests), `runft.cmd` (feature tests), `runuia.cmd` (UIA tests), `runformat.cmd` / `runxamlformat.cmd`.

### Running a single test
Tests use **TAEF** (`te.exe`, aliased to `%TAEF%` after razzle), not the VS test runner. Filter by class/method with `/name:` and wildcards:
```shell
te.exe Console.Unit.Tests.dll /name:*BufferTests*
runut *Tests.dll /name:TextBufferTests::TestInsertCharacter /waitForDebugger
```
`/waitForDebugger` pauses for you to attach (it prints the PID). Test binaries land in `bin\<Platform>\<Config>\`.

### Running / debugging the Terminal
Build & deploy the **`CascadiaPackage`** project (not `WindowsTerminal.exe` directly — it won't launch standalone; it's a packaged app). To debug in VS, set `CascadiaPackage` properties → Debug → "Application process" and "Background task process" to **Native Only**, then F5. `OpenConsole.exe` is just a locally-built `conhost.exe` for testing without replacing the system32 copy.

## Architecture

Two product families share a common core:

### Windows Terminal — `src/cascadia/` (layered, mostly C++/WinRT)
The dependency stack, innermost first:
- **`TerminalCore`** (LIB) — the `Terminal` class: buffer, color table, VT parsing, input handling. **No UI** — it must be driven by something that renders it and feeds it input.
- **`TerminalControl`** (DLL) — UWP-XAML `TermControl` embeddable in any app; owns a renderer and translates input to the core.
- **`TerminalApp`** (DLL) — the app: settings parsing, tabs & panes, command palette, other UI. Should be UWP-like only; **no Win32 UI work here.**
- **`WindowsTerminal`** (EXE) — Win32 host for `TerminalApp`: XAML islands, the window, titlebar/non-client area.
- **`CascadiaPackage`** — packages everything into the `.msix`.

Supporting projects: **`TerminalSettingsModel`** (settings objects + JSON load/save), **`TerminalSettingsEditor`** (the Settings UI), **`TerminalConnection`** (backends — `ConptyConnection`, Azure cloud shell, etc.), **`Remoting`** (multi-window/session management), **`WpfTerminalControl`** (WPF flavor of the control).

### Console host — `src/host/`
The conhost guts: buffer, input/output, windowing, server protocol, clipboard. Split into `lib` (reusable LIB) → `dll` (`conhostv2.dll` for system32) / `exe` (`OpenConsole.exe` for testing). Unit tests in `ut_host`, feature tests in `ft_*`. See `doc/ORGANIZATION.md` for a per-file map of this directory.

### Shared components (reused by both)
- **`src/terminal/parser`** — VT state machine: decodes characters from STDIN/STDOUT into verbs.
- **`src/terminal/adapter`** — turns those verbs into (near-)console-API calls.
- **`src/renderer`** — `base` (engine-agnostic layout/dispatch) plus engines: **`atlas`** (the modern D3D `AtlasEngine`), `gdi`, `uia`, `wddmcon`.
- **`src/buffer`** — the text buffer (stores UTF-16 and UTF-8).
- **`src/til`** — "Terminal Implementation Library", shared utilities incl. `til::feature` flags.
- **`src/tsf`** — Text Services Framework / IME input.

## Conventions

- **Match surrounding code.** When editing existing classes, follow their style; for brand-new code/refactors, prefer Modern C++ and the [C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines).
- Use **WIL** (`dep/wil`, see `doc/WIL.md`) smart pointers and result macros (`RETURN_HR_IF`, `LOG_IF_WIN32_ERROR`, etc.) for any Win32/NT/COM interop.
- Prefer **HRESULT or exceptions** over `NTSTATUS`. A function returning a status code should be `noexcept` and `[[nodiscard]]`; don't return a status that's always success.
- In `TerminalApp`/C++/WinRT code, mind strong/weak references and the C++/WinRT concurrency model to avoid leaks and re-entrancy bugs.
- Run `Invoke-CodeFormat` (clang-format) before sending changes. Indent is 4 spaces for C/C++/C#, 2 for JSON.
- Each project should carry unit tests in a `ut_*` folder and feature tests in `ft_*`.

### Adding a setting / feature
- New settings touch `TerminalSettingsModel` and (for UI) `TerminalSettingsEditor` — see `doc/cascadia/AddASetting.md` and `doc/cascadia/SettingsSchema.md`.
- Feature flags live in `src/features.xml` and generate `Feature_XYZ::IsEnabled()` / `TIL_FEATURE_XYZ_ENABLED` — see `doc/feature_flags.md`.
- Larger features generally require a **spec** in `doc/specs/` before implementation (see `CONTRIBUTING.md`).
