# Armored Core VI Co-op Linux Installer/Updater

This script automates the process of installing and updating the [Armored Core VI Co-op mod](https://www.nexusmods.com/armoredcore6firesofrubicon/mods/3) on Linux systems. It simplifies the installation by extracting the mod files, backing up your existing settings, and providing clear launch instructions.

## Features

* **Automatic Zip Detection:** If no path is provided, automatically finds the most recent `Armored Core VI co-op*.zip` file in your `~/Downloads` folder.
* **Settings Backup:** Preserves your `ac6_coop_settings.ini` file across updates, prompting you if changes are detected.
* **Installation Verification:** Confirms that all essential mod files are in place after extraction.
* **Clear Launch Instructions:** Provides the exact Steam launch options needed to play.

## Prerequisites

Before running the script, ensure you have the following installed:

* `unzip`

This is typically pre-installed on most Linux distributions.

**Note:** Since the mod is hosted on Nexus Mods (which has no public API), you must download the mod zip file manually before running this script.

## How to Use

### 1. Download the Mod

Visit the [Armored Core VI Co-op Nexus page](https://www.nexusmods.com/armoredcore6firesofrubicon/mods/3) and download the latest release zip file.

### 2. Download the Script

Save the `ac6coop-update.sh` script to a convenient location on your computer (e.g., `~/Downloads` or `~/Scripts`).

### 3. Make the Script Executable

The script needs executable permissions to run. Choose one of the methods below:

#### Via Terminal

Open your terminal, navigate to the directory where you saved the script, and run:

```bash
chmod +x ./ac6coop-update.sh
```

#### Via Desktop Environment (GUI)

* **Note:** The exact steps and terminology may vary slightly depending on your specific desktop environment (e.g., GNOME, KDE Plasma, XFCE, MATE).

* **Example (GNOME):**
    1. Open your file manager (e.g., "Files").
    2. Navigate to the script's location.
    3. Right-click on `ac6coop-update.sh` and select "Properties" (or "Permissions").
    4. Go to the "Permissions" tab.
    5. Check the box labeled "Allow executing file as a program" or similar.
    6. Click "Close" or "OK".

### 4. Configure the Game Directory

**Important:** Before running the script, you need to edit it to set your Armored Core VI game directory path. Open `ac6coop-update.sh` in a text editor and modify this line:

```bash
readonly GAME_DIR="/run/media/votton/Data/SteamLibrary/steamapps/common/ARMORED CORE VI FIRES OF RUBICON/Game"
```

Replace the path with your actual Armored Core VI `Game` directory location. Common paths include:

* Native Steam: `~/.steam/steam/steamapps/common/ARMORED CORE VI FIRES OF RUBICON/Game`
* Flatpak Steam: `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/ARMORED CORE VI FIRES OF RUBICON/Game`
* Custom library: `/path/to/your/SteamLibrary/steamapps/common/ARMORED CORE VI FIRES OF RUBICON/Game`

### 5. Run the Script

Once configured, you can run the script:

```bash
# Auto-detect zip in ~/Downloads
./ac6coop-update.sh

# Or specify a zip file path directly
./ac6coop-update.sh /path/to/your/downloaded/mod.zip
```

The script will:
1. Find the mod zip file (auto-detect or use provided path)
2. Verify your Armored Core VI installation
3. Back up your existing settings (if any)
4. Extract the mod files
5. Restore your settings
6. Display launch instructions

## How to Play

After installation, you need to configure Steam to launch the mod:

1. **Configure your co-op settings** in `AC6Coop/ac6_coop_settings.ini` (located in your game directory)

2. **Add Steam launch options:**
   - Right-click Armored Core VI in Steam → Properties → Launch Options
   - Add this command:
   ```
   cmd=(%command%); cmd[-1]=ac6_for_coop_launcher.exe; "${cmd[@]}"
   ```

3. **Launch Armored Core VI** via Steam as normal!

## Disabling the Mod

To disable the mod and play vanilla Armored Core VI:

* Simply remove the launch options you added in Steam (right-click Armored Core VI → Properties → Launch Options → delete the command).

## Troubleshooting

### 1. Script not running or "Permission denied"

* **Issue:** When you try to run the script, you get an error like "Permission denied."
* **Solution:** You likely forgot to make the script executable. Follow the steps in the "Make the Script Executable" section above using `chmod +x`.

### 2. "command not found" error for `unzip`

* **Issue:** The script exits with an error indicating `unzip` is not found.
* **Solution:** Install unzip using your package manager:
    * **Debian/Ubuntu:** `sudo apt install unzip`
    * **Fedora:** `sudo dnf install unzip`
    * **Arch Linux:** `sudo pacman -S unzip`

### 3. "Armored Core VI 'Game' directory not found"

* **Issue:** The script cannot locate your Armored Core VI installation.
* **Solution:**
    * Ensure Armored Core VI is installed via Steam.
    * Edit the `GAME_DIR` variable in the script to match your actual installation path (see step 4 above).

### 4. "Could not find a 'Armored Core VI co-op*.zip' file"

* **Issue:** The script cannot find the mod zip in your Downloads folder.
* **Solution:**
    * Make sure you've downloaded the mod from [Nexus Mods](https://www.nexusmods.com/armoredcore6firesofrubicon/mods/3).
    * Ensure the zip file name starts with "Armored Core VI co-op" and is in your `~/Downloads` folder.
    * Alternatively, provide the full path to the zip file as an argument: `./ac6coop-update.sh /path/to/mod.zip`

### 5. Game not launching with mod

* **Issue:** The game launches vanilla instead of the modded version.
* **Solution:**
    * Double-check that the Steam launch options are set correctly.
    * Verify that `ac6_for_coop_launcher.exe` exists in your game directory.
    * Ensure you're launching the game through Steam.

### 6. "This script cannot be run as root"

* **Issue:** You get an error about running as root.
* **Solution:** Run the script as your normal user, not with `sudo`.

## Credits

* **Mod:** [Armored Core VI Co-op](https://www.nexusmods.com/armoredcore6firesofrubicon/mods/3) on Nexus Mods
* **Script:** Based on the [Elden Ring Seamless Co-op Updater](https://github.com/youp211/ERSC-Updater-Linux/) by youp211
