# Developer Design Choices

This document explains the architectural and technical choices behind **`pssh-ui`**.

---

## 1. High-Level Architecture

```mermaid
flowchart LR
    GUI["pssh_ui/gui.py\n(Sun-Valley: Jobs, Snippets, Devices, Models)"] --> Job["pssh_ui/job_builder.py\n(OS Discovery, Model Wrappers & Filtering)"]
    GUI --> OS["pssh_ui/os_integration.py\n(Windows & macOS Theme/Locale)"]
    GUI --> Settings["pssh_ui/settings_store.py\n(%APPDATA% / ~/.config settings.xml)"]
    GUI --> Snippets["pssh_ui/snippet_store.py\n(Bundled snippets/<vendor>/<os>/*.xml)"]
    GUI --> Models["pssh_ui/model_store.py\n(Bundled model/<vendor>/*.xml)"]
    GUI --> Session["pssh_ui/session_store.py\n(%APPDATA% / ~/.config session.xml)"]
    GUI --> AirWave["pssh_ui/airwave_importer.py\n(airwaveapiclient + OS Classifier)"]
    GUI --> I18n["pssh_ui/i18n.py\n(Dynamic Transifex .po + Babel Labels)"]

    Job --> Vars["pssh_ui/variables.py\n(${var|type|regex} & ${var|['A','B']})"]
    Job --> Parser["pssh_ui/parser.py\n(! comments, CLI Errors & Audit RegEx)"]
    Job --> Runner["pssh_ui/ssh_runner.py\n(ThreadPoolExecutor + DeviceModel PTY)"]
    Runner --> Logger["pssh_ui/logger.py\n(User Config logs/YYYY-MM-DD_HH-MM-SS/*.log)"]
```

Core logic lives in pure Python modules decoupled from `tkinter`, allowing automated unit testing without requiring a desktop display.

---

## 2. User Data vs Distributed Templates (`pssh_ui/paths.py`)

* **Writable User Data** (`%APPDATA%\pssh-ui` on Windows; `~/.config/pssh-ui` or `$XDG_CONFIG_HOME/pssh-ui` on Linux/macOS): stores `settings.xml`, `session.xml`, and `logs/`, created automatically when missing.
* **Distributed Templates** (`snippets/` and `model/`): bundled inside the application directory and PyInstaller executable (`--add-data "snippets;snippets" --add-data "model;model"`), plus optional companion `snippets/` and `model/` folders beside frozen executables.
* **Zero-Code XML Discovery**: `parse_device_type()` (`CustomOS`) and `discover_device_types()` load any `<DeviceType>` defined in `model/` or `snippets/` XML files dynamically without hardcoding OS enums in the UI. `<Folder>` tags are omitted from XML schemas because subfolder structure is derived directly from directory layout.

---

## 3. Visual Design, Settings & About (`Sun-Valley-ttk-theme`)

* **OS Auto Defaults**: Both Theme and Language default to `"auto"` (**Auto (OS Default)**) on Windows and macOS (`pssh_ui/os_integration.py`). Global settings live in `settings.xml` (accessible via **`⚙`**; integer validation blocks decimal timeouts).
* **Header & About**: Displays the transparent PNG app icon generated in `assets/`, the `"Config & Audit Automation"` subtitle, an **`ⓘ`** dialog showing app metadata + clickable Git URL (`get_repository_url()` parsing `.git/config`), and **`⚙`**.
* **Circular 4-Step Wizard**: Step headers render crisp numbered circles (`1`–`4`); earlier steps remain clickable to navigate back without advancing ahead. `Snippets *` starts blank (`""`), **Audit and Remediate** reveals **Audit Validation RegEx**, and Step 4 offers a dynamic checkbox to append `<WriteCommand>` (`write memory`) when defined on the active `DeviceModel`.
* **Row-Level Actions & `Job Details`**: **Jobs**, **Snippets**, **Devices**, and **Device Models** expose inline row icons; **Job Details** highlights **bold** counts, borderless surfaces, and per-row log viewing.

---

## 4. `DeviceModel` Automation & Paramiko PTY (`pssh_ui/ssh_runner.py`)

`ArubaSSHClient` uses an interactive PTY (`invoke_shell(term="vt100")`) driven by the selected `DeviceModel`:
1. Matches `PagerPromptRegex` / `Press any key to continue` and issues `DisablePagingCommand` (`no page`).
2. Detects `UsernamePromptRegex`, `PasswordPromptRegex`, and `EnablePasswordPromptRegex` so credential prompts or privilege escalation (`EnableCommand = enable`) work automatically when switches challenge the automation session.
3. `wrap_commands_with_model()` prepends `PreConfigCommands` (`configure terminal`) and appends `PostConfigCommands` (`end`) — plus `WriteCommand` when checked in Step 4 — only for `Config` jobs, eliminating duplicate `configure terminal` boilerplate in XML snippets while avoiding duplicate boundary commands.
4. `validate_audit_regex()` verifies every active RegEx line from `<AuditRegex>` against combined switch output after execution.

---

## 5. Security & Release Automation

* **Password-Free Disk State**: `settings_store.py` and `session_store.py` never persist SSH, Enable, or AirWave passwords, and `VariableSpec.is_secret` (`field_type == "password"`) masks/omits secret template inputs.
* **PyInstaller & Release Workflow**: `.github/workflows/release.yml` bundles `--icon assets/pssh-ui.ico`, `assets/`, `snippets/`, `model/`, `locales/`, and `sv_ttk` into `pssh-ui-x64.exe`, injecting release tag & GitHub repository metadata automatically.
