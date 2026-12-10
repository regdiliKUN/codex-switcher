[简体中文](README.md) | **English** | [日本語](README.ja.md)

# Codex Switcher (standalone EXE)

> **Open-source note**: the repository root is the **iterated development source** (60 rounds of quality iteration: config-rewrite robustness,
> gateway process management, COM resource lifecycle, cross-platform fallbacks, etc.). `release/` keeps the historical release archive
> (the `2026.10.24` package and checksum list). Source changes only reach the EXE after repackaging with PyInstaller as described below.
> The `python` field in `config/runtime.json` is empty by default; the program discovers a local interpreter automatically.

> **Note:** the interface is currently in **Chinese**.

Replaces the old "desktop shortcut → pythonw.exe runs a .py script" launch method with a **double-click-and-go**
standalone executable. Only one shortcut stays on the desktop, and right-click → Open file location goes straight to
`I:\CodexSwitcher\CodexSwitcher.exe`.

---

## Quick start

1. Double-click "Codex 切换器" (Codex Switcher) on the desktop.
2. Choose a provider (official account / Duanyan API key / DeepSeek) → choose a model → "应用并重启 Codex" (Apply and restart Codex).

The configuration is still written to `C:\Users\<you>\.codex\config.toml`, with backups still in
`C:\Users\<you>\.codex\backups\`, so **all behaviour, state and keys of the old switcher are unchanged**.

---

## Folder structure

```
I:\CodexSwitcher\
├── CodexSwitcher.exe          main program (single file, 12 MB, includes the Python runtime + tkinter)
├── assets\
│   ├── icon.ico               multi-size icon (16/24/32/48/64/128/256)
│   ├── icon-16.png ... icon-512.png
│   ├── preview-sizes.png      size overview (dark/light)
│   ├── preview-desktop.png    real-size desktop simulation
│   └── evolution.png          20-round iteration evolution chart
├── config\
│   └── runtime.json           runtime configuration (Python path for the gateway)
├── src\                       source (editable; repackage after changes)
│   ├── codex_switcher.py      UI
│   ├── codex_switch_core.py   switching logic / config rewriting / gateway control
│   └── shell_link.py          ctypes IShellLink (creates .lnk)
├── tools\
│   ├── make_icon.py           icon rendering (all 20 rounds of parameters are in here)
│   └── install_shortcut.py    rebuild the desktop shortcut
├── docs\
│   └── 图标迭代记录.md         icon iteration record (Chinese)
└── build\
    ├── CodexSwitcher.spec     PyInstaller config
    ├── version_info.txt       EXE version info
    └── backup\                old shortcut backups
```

---

## About "dependencies" (important)

| Part | Depends on a local Python? |
|---|---|
| Main UI (choose provider / model / write config / restart Codex) | **No**, the Python runtime is packed into the EXE |
| Background gateway for Duanyan API key mode (`gateway.py`) | **Yes**, needs a Python 3 on the machine |

Why: the local gateway for Duanyan mode, `C:\Users\<you>\.codex\intern-gateway\gateway.py`, is a
resident standalone HTTP process; the original architecture was always "main program + gateway script" as two processes. It's not a source-script dependency
but a component of that feature itself.

The program looks for that Python in the following order and uses the first one found — **no manual configuration needed**:

1. Environment variable `CODEX_SWITCHER_PYTHON`
2. The `python` field in `config\runtime.json`
3. The original interpreter / `pythonw.exe` on PATH
4. `Python3*` under `C:\`, `C:\Program Files`, `%LOCALAPPDATA%\Programs\Python`

If none is found, only Duanyan mode reports "gateway failed to start" (and writes the reason to `gateway.err.log`);
**it never launches extra switcher windows** — the program fixed the recursive launch problem of "mistaking the EXE itself for the interpreter".
Official account and DeepSeek modes keep working normally.

---

## FAQ

**Q: Does it take a second or two for the window to appear after double-clicking?**
A: A single-file EXE unpacks its built-in runtime to `%TEMP%` (about 25 MB) on every start; that's the normal cost of onefile
mode. For instant start, repackage in folder mode (see below).

**Q: Antivirus warns / blocks it?**
A: Unsigned EXEs packaged with PyInstaller are often flagged heuristically. Add it to your trusted list; the program uploads no
data (only Duanyan mode connects to `discovery-api.intern-ai.org.cn`).

**Q: The desktop icon is still the old one?**
A: That's the Windows icon cache. Run
`python tools/install_shortcut.py` once (it rebuilds the shortcut and refreshes the cache),
or restart "Windows Explorer" in Task Manager.

**Q: Moved your Python installation?**
A: Change the `python` field in `config\runtime.json`, or delete the field to let it search automatically.

---

## Repackaging

```bash
# 1) Prepare a Python 3.12 venv with tkinter
python -m venv venv
venv\Scripts\pip install pyinstaller pillow

# 2) Package
venv\Scripts\pyinstaller --noconfirm --onefile --windowed ^
  --name CodexSwitcher ^
  --icon "I:\CodexSwitcher\assets\icon.ico" ^
  --add-data "I:\CodexSwitcher\assets\icon.ico;assets" ^
  --version-file "I:\CodexSwitcher\build\version_info.txt" ^
  --distpath "I:\CodexSwitcher" ^
  --workpath "I:\CodexSwitcher\build\work" ^
  --specpath "I:\CodexSwitcher\build" ^
  "I:\CodexSwitcher\src\codex_switcher.py"

# 3) Rebuild the shortcut
venv\Scripts\python tools\install_shortcut.py

# 4) Regenerate the icon (optional)
venv\Scripts\python tools\make_icon.py assets
```

> For instant start, replace `--onefile` with `--onedir`; the output becomes a `CodexSwitcher\` folder
> (EXE at the folder root); put the whole folder in the same place on drive I.

---

## Code changes compared with the original

Only three, all to adapt to "packaged as an EXE":

1. `codex_switcher.py`
   - `HERE` is derived from `sys.executable` (after packaging, `__file__` points to the temporary unpack folder)
   - New `resource_path()`: looks for the icon next to the EXE → in `assets\` → in the bundled copy
   - `main()` sets an `AppUserModelID` so the taskbar uses this program's icon instead of Python's
2. `codex_switch_core.py`
   - `_pythonw()` rewritten as `_pick_python()` with multi-path lookup (otherwise after packaging `sys.executable`
     is this EXE and it would launch itself recursively)
   - In `reset_gateway_state()`, `sys.executable` → `_python()`
3. New `config\runtime.json`

The main business logic (mode definitions, config.toml rewriting, restarting Codex) is unchanged; how the gateway subprocess is launched,
credential reading, health checks and the UI event pump were hardened for robustness (see "20 轮迭代记录.md" in the root, Chinese).

## License

AGPL-3.0, see [LICENSE](LICENSE).
