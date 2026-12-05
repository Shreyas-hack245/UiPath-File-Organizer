# Automated Local File Organization via UiPath RPA

An offline **UiPath Studio** automation workflow that organizes files in your local `Downloads` directory into subfolders dynamically based on file extensions, with a toggleable **Auto Mode** (`Run Once` vs. `Watch Folder Continuously`) and safe handling for incomplete browser downloads.

## Features

* **Dynamic Extension Folders:** Extracts each file's extension in lowercase (`pdf`, `docx`, `png`, `jpg`, `exe`, `zip`, or any new extension) and creates a matching folder automatically if it does not exist. Files without an extension are routed to `no_extension`.
* **Toggleable Auto Mode:** Prompts at startup via **Input Dialog** so you can choose between:
  * **Run Once (Auto Mode OFF):** Sorts existing files in a single pass and exits.
  * **Watch Folder Continuously (Auto Mode ON):** Loops every 5 seconds to sort newly downloaded files until stopped in UiPath Studio.
* **Temporary Download Protection:** Skips incomplete browser download files (`.crdownload`, `.part`, `.tmp`) and logs them to prevent moving partial files.
* **100% Offline Execution:** Operates directly on the local file system using `UiPath.System.Activities` without requiring external APIs or cloud connections.

## Project Structure

```text
LocalFileOrganizer/
├── Main.xaml      # Main automation sequence, mode switch, loop, and file routing logic
└── project.json   # UiPath project metadata and dependency configuration (UiPath.System.Activities)
