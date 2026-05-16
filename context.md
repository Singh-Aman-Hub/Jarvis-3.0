# MARK XXXIX Context

## What This Repository Is
MARK XXXIX is a cross-platform, voice-first desktop assistant built around a live Gemini audio session. The app combines speech input/output, screen and camera vision, OS automation, browser automation, file handling, long-term memory, and task orchestration into a single assistant experience.

The main runtime entry point is [main.py](main.py), which creates the UI, loads the API key and prompt, connects to the Gemini Live model, listens to microphone audio, plays assistant audio, and dispatches tool calls into the action modules under [actions/](actions).

## Core Architecture
The app is organized into four layers:

- UI layer: [ui.py](ui.py) provides the desktop interface, state display, file drop handling, logs, and system metrics.
- Orchestration layer: [main.py](main.py) manages the Gemini Live session, audio streaming, tool routing, memory injection, and reconnect logic.
- Action layer: files in [actions/](actions) implement the actual capabilities such as browser control, file operations, desktop control, messaging, reminders, and vision.
- Memory/config layer: [memory/](memory) and [config/](config) persist assistant context, user identity, OS selection, and API keys.

## User-Facing Capabilities

### 1. Real-Time Voice Assistant
The assistant supports continuous microphone input and spoken responses through Gemini Live. It can hold a live conversation, speak answers, listen for follow-up commands, and keep the interface state in sync with listening, thinking, and speaking states.

Implemented in [main.py](main.py) using the Gemini Live API and `sounddevice` audio streams.

### 2. Screen and Camera Vision
The assistant can inspect the display or webcam and answer questions about what it sees. This is triggered through the `screen_process` tool and handled by [actions/screen_processor.py](actions/screen_processor.py).

Supported vision behaviors include:
- Screen capture and analysis
- Camera capture and analysis
- OCR and scene understanding
- Spoken vision responses through the assistant pipeline

### 3. General Web Search
The assistant can search the web using Gemini-backed search with DuckDuckGo fallback. It can also compare multiple items on a chosen aspect.

Implemented in [actions/web_search.py](actions/web_search.py).

Supported modes:
- Search
- Compare multiple items
- Fallback result formatting when Gemini search is unavailable

### 4. Browser Automation
The assistant can control browsers and browser tabs for navigation, clicking, typing, scrolling, form filling, screenshots, switching tabs, and opening URLs.

Implemented in [actions/browser_control.py](actions/browser_control.py).

Supported browser targets include:
- Chrome
- Edge
- Firefox
- Brave
- Opera
- Opera GX
- Vivaldi
- Safari where supported by the OS/browser stack

### 5. System and Computer Control
The assistant can directly manipulate the computer with mouse, keyboard, clipboard, and window actions.

Implemented in [actions/computer_control.py](actions/computer_control.py) and [actions/computer_settings.py](actions/computer_settings.py).

Supported operations include:
- Typing and smart typing
- Clicking and double clicking
- Dragging and moving the mouse
- Hotkeys and key presses
- Scrolling
- Copy/paste
- Waiting and focus switching
- Screenshots
- Window management
- Volume control
- Brightness control
- Full screen, minimize, maximize, close tab/window, refresh, task manager, show desktop
- Wi-Fi, shutdown, restart, lock screen, and other OS controls where the local platform supports them

### 6. File and Folder Management
The assistant can list, create, delete, copy, move, rename, read, write, and organize files and folders.

Implemented in [actions/file_controller.py](actions/file_controller.py).

Supported shortcuts include:
- desktop
- downloads
- documents
- pictures
- music
- videos
- home

This module includes safety checks to prevent unsafe access outside the allowed roots and uses trash-based deletion when available.

### 7. Universal File Processing
The assistant can process uploaded files or a currently selected file from the UI. This is one of the most powerful parts of the app.

Implemented in [actions/file_processor.py](actions/file_processor.py) and wired through [main.py](main.py).

Supported file families include:
- Images: describe, OCR, resize, convert, compress, crop, info
- PDFs: summarize, extract text, convert to Word, analyze, reformat, info
- Word documents and text files: summarize, extract, fix, reformat, translate hint, word count, bullet conversion
- CSV and Excel: analyze, stats, filter, sort, convert, info
- JSON/XML: validate, format, analyze, convert, extract
- Code files: explain, review, fix, optimize, run, document, test
- Audio: transcribe, trim, convert, info
- Video: trim, extract audio, extract frame, compress, transcribe, info, convert
- Archives: list and extract
- Presentations: summarize and extract text

### 8. YouTube Control
The assistant can open YouTube videos, summarize transcripts, fetch video information, and show trending videos.

Implemented in [actions/youtube_video.py](actions/youtube_video.py).

Supported actions include:
- Play a searched video
- Summarize a video transcript
- Get video info from a URL
- Show trending videos by region

### 9. Messaging and Notifications
The assistant can send messages through desktop and web messaging apps and schedule reminders.

Implemented in [actions/send_message.py](actions/send_message.py) and [actions/reminder.py](actions/reminder.py).

Supported messaging targets include:
- WhatsApp
- Telegram
- Signal
- Discord
- Instagram
- Messenger

Reminder behavior includes:
- Scheduling a future reminder
- Generating OS-specific notification scripts
- Using Task Scheduler on Windows
- Using LaunchAgents on macOS
- Using notify-send or similar paths on Linux

### 10. Weather and Travel
The assistant can look up weather and flights.

Implemented in [actions/weather_report.py](actions/weather_report.py) and [actions/flight_finder.py](actions/flight_finder.py).

Weather behavior:
- Opens a Google weather search for a city and optional time qualifier
- Uses the browser to display the result

Flight behavior:
- Parses date expressions
- Opens Google Flights with route and cabin parameters
- Attempts to extract flight options and summarize them with Gemini
- Can save or speak the results

### 11. Game Management
The assistant can manage Steam and Epic game workflows.

Implemented in [actions/game_updater.py](actions/game_updater.py).

Supported operations include:
- Update games
- Install games
- List installed games
- Check download status
- Schedule updates
- Cancel scheduled updates
- Optionally shut down the machine when downloads finish

### 12. Desktop Automation and Wallpaper
The assistant can change wallpaper and perform desktop organization tasks.

Implemented in [actions/desktop.py](actions/desktop.py).

Supported operations include:
- Set wallpaper from a local image
- Set wallpaper from a URL
- Organize desktop items
- Clean desktop items
- List desktop items
- Return desktop stats
- Execute a safer desktop task flow when allowed

### 13. Code Writing and Debugging
The assistant can generate, explain, run, and build code files.

Implemented in [actions/code_helper.py](actions/code_helper.py).

Supported behavior includes:
- Write new code
- Edit existing code
- Explain code
- Run code files
- Build code files
- Auto-detect intent from the request
- Take screenshots during screen-debug tasks
- Fix code based on runtime errors

### 14. Multi-File Development Agent
The assistant can scaffold complete multi-file projects from scratch.

Implemented in [actions/dev_agent.py](actions/dev_agent.py).

Supported behavior includes:
- Plan a project structure
- Generate files in dependency order
- Install dependencies where needed
- Fix build or runtime issues during generation
- Open the resulting project in VS Code when supported by the workflow

### 15. Autonomous Task Queue
The assistant can queue complex tasks that require multiple steps and multiple tools.

Implemented through [agent/task_queue.py](agent/task_queue.py) and the `agent_task` tool declared in [main.py](main.py).

This is intended for workflows like:
- Research followed by saving results
- File discovery and organization
- Multi-step actions that should run asynchronously

### 16. Persistent Memory
The assistant stores long-term facts about the user and injects them into the system prompt at runtime.

Implemented in [memory/memory_manager.py](memory/memory_manager.py) and [memory/long_term.json](memory/long_term.json).

Memory usage includes:
- Identity facts
- Preferences
- Projects
- Relationships
- Notes and future plans

The `save_memory` tool in [main.py](main.py) writes directly into long-term memory.

## Platform Support
The codebase is built to run on Windows, macOS, and Linux, but behavior depends on the local OS, desktop environment, installed applications, and permissions.

### Windows
Windows support is strongest for:
- Task Scheduler-based reminders
- Volume and brightness control
- App launching by executable name or Start menu search
- Steam and Epic workflows
- Native hotkeys and window management
- Messaging apps that can be opened through desktop automation

### macOS
macOS support includes:
- AppleScript-based volume, brightness, wallpaper, and window actions where available
- Open-by-application-name launching
- LaunchAgent-based reminders
- Safari and other macOS browser/app behaviors when installed
- Command-key equivalents for shortcuts

### Linux
Linux support is present throughout the code, but results depend heavily on the desktop environment and installed utilities.

Common Linux paths include:
- `xdg-open`, `gtk-launch`, `gsettings`, `wmctrl`, `brightnessctl`, `notify-send`, and similar desktop tools
- GNOME, KDE, and XFCE-specific wallpaper and control flows
- Browser and app launching through binaries or desktop launchers

## How The Assistant Actually Works
At startup, [main.py](main.py) performs the following sequence:

- Loads the Gemini API key from [config/api_keys.json](config/api_keys.json)
- Loads the system prompt from [core/prompt.txt](core/prompt.txt)
- Injects long-term memory into the prompt if present
- Connects to the Gemini Live model named `models/gemini-2.5-flash-native-audio-preview-12-2025`
- Starts microphone capture and audio playback
- Receives tool calls from the model and routes them to the relevant action modules
- Reconnects automatically if the live session fails

## Practical Limits
This repository is powerful, but it is not magical. Its behavior is bounded by the local machine, the operating system, installed dependencies, and external services.

Important limitations:
- It depends on an active Gemini API key and network connectivity for most intelligent features.
- The live assistant requires websocket connectivity to Gemini Live and can fail or reconnect if the handshake times out.
- Some features rely on optional third-party packages that may not be installed by default.
- Several automation flows assume the target app, browser, or desktop environment is already installed and reachable.
- File operations are intentionally restricted to safe roots in some modules.
- Desktop automation and browser automation can break if UI layouts, selectors, or application states change.
- Some features are best-effort rather than guaranteed, especially when driven by screen scraping, OCR, or UI automation.
- The codebase mixes `google.genai` in the live assistant with `google.generativeai` in some action modules, which can produce deprecation warnings and future maintenance work.

## Notable Implementation Details
- The assistant uses a voice persona and a built-in system prompt, not a separate large application framework.
- The tool surface is declared centrally in [main.py](main.py) and then dispatched to the action modules.
- The UI tracks assistant state and system metrics.
- Some modules are designed to keep speaking or logging while a tool executes.
- Uploaded files are routed through the file processor automatically when available.

## Files That Matter Most
- [main.py](main.py)
- [ui.py](ui.py)
- [config/__init__.py](config/__init__.py)
- [config/api_keys.json](config/api_keys.json)
- [core/prompt.txt](core/prompt.txt)
- [actions/](actions)
- [agent/](agent)
- [memory/](memory)

## Summary
MARK XXXIX is a broad desktop automation assistant with live voice interaction, vision, browser control, file intelligence, messaging, reminders, travel lookup, game management, code generation, and persistent memory. The maximum it can do is limited by local OS access, installed dependencies, the availability of external services, and how well the current UI state matches the automation flow.
