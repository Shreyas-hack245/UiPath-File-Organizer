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
```
## How to Open in UiPath Studio

1. Clone or download this repository to a folder on your computer (and extract the ZIP if downloaded as an archive)[cite: 12, 13].
2. Launch **UiPath Studio**[cite: 13].
3. On the Studio start screen, click **Open a Local Project** (or go to **Home → Open → Local Project**)[cite: 13].
4. Browse to your cloned repository folder, select **`project.json`**, and click **Open**[cite: 12, 13].
5. Once loaded, double-click **`Main.xaml`** in the **Project** / **Explorer** panel if it is not already open on the designer canvas[cite: 12, 13].

## How to Run

1. Click **Run** (the Play button) in the top ribbon of **UiPath Studio**[cite: 12, 13].
2. When the **Automatic Mode Switch** dialog appears, type **`ON`** for continuous watching or **`OFF`** for a single run, then click **OK**[cite: 12].
3. If you chose **`ON`**, the workflow checks `Downloads` every 5 seconds—click **Stop** in UiPath Studio's top toolbar when you want to stop it[cite: 12].

## Configuration

* **Target Folder (`sourceFolder`):** Defaults to `Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), "Downloads")`. Update its default value in the **Variables** panel in `Main.xaml` to sort a different directory[cite: 12].
* **Watch Interval:** In `ON` mode, the workflow waits `5` seconds between folder scans (`TimeSpan.FromSeconds(5)`). Edit the **Delay** activity inside `Main.xaml` to change the interval[cite: 12].
