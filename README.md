# ✨ Kyaa!! — Automated Anime Library Refresher & Controller ✨

⚡ **A modern, frameless Flutter desktop controller that monitors your local anime collection, resolves missing episodes with a change-agnostic Python engine, and streams high-quality downloads straight to disk.**

Built specifically for Windows desktop enthusiasts using Flutter and Python, **Kyaa!!** brings real-time NDJSON progress tracking, AMOLED theming, and hands-free background scheduling to your unwatched anime library! Whether you want to trigger one-click episode syncs, manage ignored folders visually, or rely on season-guarded, change-agnostic web scraping that survives website layout updates, Kyaa!! delivers a seamless desktop experience right out of the box. 🚀

**Homepage & Documentation**: [Kyaa!! Documentation Portal](https://kyaa-anime.vercel.app/)

## 📦 Requirements & Installation

Before installing or building from source, ensure your environment meets the minimum version constraints defined in `pubspec.yaml` and `backend/requirements.txt`:

* **Flutter SDK (`>= 3.24`) & Dart SDK (`^3.12.2`):** Core cross-platform desktop UI framework for Windows x64.
* **Python (`>= 3.10`):** Powers the bundled `backend/` synchronization engine, Camoufox stealth scraper, and SQLite state store.
* **Core Flutter Packages (`pubspec.yaml`):** `window_manager` (`^0.4.3`), `file_picker` (`^8.1.7`), `path` (`^1.9.0`), `lucide_icons_flutter` (`^3.1.18`).
* **Core Python Packages (`backend/requirements.txt`):** `playwright` (`>= 1.40.0`), `camoufox` (`>= 0.5.6`), `httpx` (`>= 0.27.0`), `thefuzz` (`>= 0.22.1`), `python-dotenv` (`>= 1.0.0`).

Clone the repository, install Flutter and Python dependencies, and launch on Windows:

```powershell
git clone https://github.com/AceBurgundy/Automatic-Anime-Updater-GUI.git
cd Automatic-Anime-Updater-GUI
flutter pub get

# Set up the bundled Python backend environment
cd backend
python -m venv env
.\env\Scripts\activate
pip install -r requirements.txt
playwright install firefox
cd ..

# Launch the Flutter desktop application
flutter run -d windows
```

## 🚀 Core Features

* 🧭 **Change-Agnostic Semantic Backend:** Uses URL patterns, accessible roles, and form semantics in `backend/core/scraper.py` to discover download links, follow interstitial redirects, and trigger Kwik streams without relying on fragile CSS IDs or class names.
* 🎯 **Season-Guarded Multi-Tier Search & Alias Resolution:** Pairs progressive query decomposition (`backend/core/ai_helper.py`) with AniList/Jikan Romaji aliases and strict season/act/part guards so sequels never collide with Season 1 and English folders resolve accurately.
* 📊 **Real-Time NDJSON Tasks Cockpit:** Displays live download percentages, transfer speeds (MB/s), byte counters, status chips, and expandable error tracebacks powered by `CliBridgeService` and `--start-automation-stream`.
* 📁 **Visual Library & Ignore-List Controls:** Bind your anime root directory with a native Windows folder picker and manage SQLite-persisted ignored folders/files directly inside `SettingsView`.
* ⏰ **Flexible Automated Scheduling:** Configure per-day triggers (`M`–`S`), an *Everyday* master toggle, and 12-hour run times with dedicated Play/Pause lifecycle controls in `SchedulingView`.
* 🎨 **4 Custom AMOLED Themes:** Switch instantaneously between **Mango Yellow**, **Purple Iris**, **Ocean Cyan**, and **Emerald Mint** with persistent local theme state via `ThemeController`.

## 💻 Quick Start & Usage Examples

Below is a step-by-step breakdown of how to configure **Kyaa!!** and drive each core workflow from the desktop controller.

### 1️⃣ Initialization & Library Setup ⚙️

![Settings View](images/settings.png)

Open the **Settings** tab to select your local unwatched anime folder, download the local AI model weights, configure preferred resolution (`1080p`, `720p`, `480p`, `360p`) and audio mode (`sub`, `dub`), and manage ignored folders.

```powershell
# Equivalent backend configuration commands invoked by CliBridgeService
python backend/main.py --set-target-directory "D:\Videos\Anime Unwatched"
python backend/main.py --set-preferred-resolution 1080
python backend/main.py --set-audio-preference sub
python backend/main.py --ignore Others
```

### 2️⃣ Live Episode Sync & NDJSON Monitoring 📊

![Tasks View](images/tasks.png)

Click **Play** in the **Tasks** tab to launch `--start-automation-stream`. Live progress bars, speeds, and error diagnostics stream directly from the Python backend without polling.

```json
{"string_event":"download_update","string_timestamp":"2026-12-06T14:05:12+00:00","string_anime_name":"Sousou no Frieren","int_episode_number":1,"string_filename":"Sousou no Frieren 01.mp4","string_download_status":"in-progress","float_progress_percentage":48.5,"int_downloaded_bytes":167772160,"int_total_bytes":346030080,"float_speed_mbps":8.42,"string_short_error_message":"","string_error_log_message":""}
```

### 3️⃣ Automated Background Scheduling ⏰

![Scheduling View](images/scheduling.png)

Select active days and trigger times in the **Scheduling** tab, then press **Play** to arm background synchronization or **Pause** to unregister active schedules cleanly.

```powershell
# Register or unregister Windows Task Scheduler background automation
python backend/main.py --setup-task-scheduler
python backend/main.py --remove-task-scheduler
```

### 4️⃣ Dynamic AMOLED Theme Switching 🎨

![Themes View](images/themes.png)

Open the **Themes** tab to preview and activate any of the four AMOLED color palettes (`Mango Yellow`, `Purple Iris`, `Ocean Cyan`, `Emerald Mint`) with immediate live UI updates.

```dart
// Programmatic theme switching via ThemeController
themeController.selectTheme(AppThemeType.purpleIris);
```

## 🧩 The Controller & Configuration System

Kyaa!! leverages a clean Dart-to-Python subprocess bridge (`CliBridgeService`) paired with strongly typed theme palettes and SQLite backend persistence:

* **`CliBridgeService` (`lib/core/services/cli_bridge_service.dart`):** Orchestrates backend invocations (`--start-automation-stream`, `--list-ignored`, `--ignore`, `--unignore`, `--reset-ignored`, `--download-model`) and parses NDJSON event streams.
* **`SubprocessService` (`lib/core/services/subprocess_service.dart`):** Manages Windows subprocess lifecycles, environment discovery (`env\Scripts\python.exe` / `.venv\Scripts\python.exe`), and clean process termination.
* **`backend/core/scraper.py` & `backend/core/ai_helper.py`:** Implements change-agnostic semantic DOM discovery, season-guarded fuzzy + Romaji alias matching, Cloudflare circuit-breaker failover, and stall-protected Kwik streaming.
* **`ThemeController` (`lib/core/theme/theme_controller.dart`):** Controls AMOLED color palettes and design tokens across all views. Available themes: `mangoYellow`, `purpleIris`, `oceanCyan`, `emeraldMint`.

## 🗂️ Project Architecture

For contributors, the repository cleanly separates the Flutter desktop frontend, Python automation backend, and interactive documentation:

* **`lib/main.dart`:** Application entry point, frameless window initialization (`window_manager`), and root shell wiring.
* **`lib/widgets/views/`:** Primary UI screens (`tasks_view.dart`, `settings_view.dart`, `scheduling_view.dart`, `themes_view.dart`).
* **`lib/core/services/`:** Subprocess bridge services (`cli_bridge_service.dart`, `subprocess_service.dart`, `ai_subprocess_service.dart`).
* **`lib/core/theme/` & `lib/core/constants/`:** AMOLED palettes, theme controller, spacing tokens, and app constants.
* **`backend/`:** Bundled Python automation engine (`main.py`, `core/pipeline.py`, `core/scraper.py`, `core/ai_helper.py`, `core/database.py`, `core/downloader.py`, `tests/test_components.py`).
* **`documentation/`:** Interactive Material Design 3 SPA documentation portal generated via `/documentation-builder`.
* **`packaging/`:** Windows installer scripts (`Install-Kyaa.ps1`, `Setup.bat`, Inno Setup definitions).

## 🔗 Links & Repository

* **Repository & Source Code**: [https://github.com/AceBurgundy/Automatic-Anime-Updater-GUI](https://github.com/AceBurgundy/Automatic-Anime-Updater-GUI)
* **Standalone CLI Engine**: [https://github.com/AceBurgundy/Anime-Refresher-CLI](https://github.com/AceBurgundy/Anime-Refresher-CLI)
* **Documentation Portal**: [https://kyaa-anime.vercel.app/](https://kyaa-anime.vercel.app/)
* **Issue Tracker**: [https://github.com/AceBurgundy/Automatic-Anime-Updater-GUI/issues](https://github.com/AceBurgundy/Automatic-Anime-Updater-GUI/issues)

## 📜 License

This project is licensed and distributed under the **Mozilla Public License (MPL)**.

## 👤 Author

* **Name:** AceBurgundy
* **Email:** samadriansabalo99@gmail.com
