# User Guide

## 1. Installation & Startup

### From Release Binary (Windows)
Download `pssh-ui-x64.exe` from the repository's **GitHub Releases** page and run it directly.

### From Source
```bash
pip install -r requirements.txt
python main.py
```

*Requires Python **3.10+** with `tkinter` enabled (`python3-tk` on Debian/Ubuntu).*

---

## 2. Configuration Directory & Bundled Assets

`pssh-ui` keeps user configuration state separate from distributed XML templates:

* **User Config, State & Logs** *(created automatically if missing)*:
  * **Windows**: `%APPDATA%\pssh-ui\` (`settings.xml`, `session.xml`, `logs/`)
  * **Linux / macOS**: `~/.config/pssh-ui/` (or `$XDG_CONFIG_HOME/pssh-ui/`, containing `settings.xml`, `session.xml`, `logs/`)
* **Bundled Snippets & Device Models** *(shipped inside the application / executable)*:
  * `snippets/<vendor>/<os>/*.xml` — Reusable configuration and audit templates (e.g. `snippets/aruba/aoss/`, `snippets/aruba/aoscx/`).
  * `model/<vendor>/*.xml` — Switch automation driver definitions (e.g. `model/aruba/aoss.xml`, `model/aruba/aoscx.xml`).
  * Additional XML files dropped into `snippets/` or `model/` (including beside the `.exe` in frozen builds) are discovered automatically at startup with zero code changes.

---

## 3. Header Controls & Settings (`⚙` and `ⓘ`)

* By default, both **Language** and **Dark Theme** default to **Auto (OS Default)** on Windows and macOS.
* Click **`⚙`** in the top-right header to open **Settings**:
  * **Appearance**: Choose **Language** (`Auto (OS Default)`, `English`, `Português (Brasil)`, or any `.po` catalog placed under `locales/`) and **Dark Theme** (`Auto (OS Default)`, `Light`, `Dark`).
  * **SSH & Execution Defaults**: Configure integer **Default SSH Port**, **Max Parallel Executions**, **Connect Timeout (s)**, and **Command Timeout (s)** (persisted in `settings.xml`, never storing passwords).
* Click **`ⓘ`** to the right of **`⚙`** to view the app icon, version, and clickable Git repository link.

---

## 4. Workspace Tabs (`Jobs`, `Snippets`, `Devices`, `Device Models`)

### `Device Models` Tab
* Manage XML driver definitions in `model/<vendor>/<os>.xml`:
  * Prompt/automation regexes (`CLI Prompt RegEx`, `Username Prompt RegEx`, `Password Prompt RegEx`, `Enable Command`, `Enable Password Prompt RegEx`, `Pager / Banner RegEx`, `Disable Paging Command`).
  * Common task command wrappers (`Pre-Config Commands` like `configure terminal`, `Post-Config Commands` like `end`, `Write / Save Command` like `write memory`, and `Pre/Post Audit Commands`) so individual **Config** snippets stay clean without repeating `configure terminal`.
* Click row icons (**`✎`** Edit, **`🗑`** Delete) or **+ Add Model** to customize or create platform models.

### `Devices` Tab
* Import switches via **Import from AirWave...** or click **+ Add Device** to add switches manually (`Device Name`, `IP Address`, `Model`, `Switch OS`, `Group`, `SSH Port`).
* Use row icons (**`✎`** Edit, **`🗑`** Delete) on each device row. Both **Model** and **Group** dropdowns track values assigned to active devices dynamically.

### `Snippets` Tab
* Browse, filter, import, export, edit (**`✎`**), or delete (**`🗑`**) XML command templates.
* Choosing **Audit and Remediate** reveals the **Audit Validation RegEx** textarea (`1 pattern per line`). Lines starting with `!` are ignored.

---

## 5. Creating & Running Jobs (`Jobs` Tab)

Click **+ Add Job** to open the 4-step wizard (clickable circular step numbers allow returning to previous steps at any time without advancing ahead):

1. **Config Command**: Select `Job Type` (`Config` / `Audit and Remediate`), enter `Job Name` (starts empty), choose `Device Type` & `Device Model`, and pick a **Snippet** (blank by default until chosen). Customize commands in the syntax-highlighted editor; for `Audit and Remediate`, review or add patterns in **Audit Validation RegEx**.
2. **Parameters**: Fill inputs rendered dynamically (`Entry`, masked `|password|` with **Show**, or read-only list `Dropdown`), with live **`✓`** / **`✗`** validation indicators.
3. **Select Device**: Shows **Snippet Target OS** and all registered devices with per-column filters.
4. **Confirm**: Enter **SSH Username**, **SSH Password**, optional **Enable Password**, integer **SSH Port** / **Max Parallel Executions**, optionally check **Run write command (`write memory`)** (shown when supported by the Device Model on Config jobs), review read-only **Resulting Commands**, and click **Run Job**.

---

## 6. Inspecting Jobs, Actions & Logs

* **Jobs** rows provide inline **`⏹`** (stop running) and **`🗑`** (delete finished) action buttons.
* **Job Details**:
  * **Details** *(default)*: Displays bold **Devices** counters (`Total`, `✓ Success`, `⚠ Failed`), borderless **Description**, **Config Commands**, and **Audit Validation RegEx** (when applicable).
  * **Devices**: Lists per-switch status (`Device`, `IP Address`, `Status`, `Start Time`, `End Time`, `Operation Result`, `Log`), **Open Logs Folder**, and a **`📄`** icon on every row to open the switch `.log` file (or error viewer).
