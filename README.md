# 📺 Android TV Box Automation Tool

A comprehensive, robust GUI application designed for automating Android TV box configuration, debloating, and management via ADB and UIAutomator2. 

---

## 🎥 Video Demo



https://github.com/user-attachments/assets/7c433e0c-b8b6-40f7-a37f-68784668b815



---

## ✨ Key Features

- **📱 APK Management:**
  - One-click install for single or multiple APKs.
  - List and search all installed user & system apps.
  - Uninstall apps directly from the UI with safety warnings for system apps.
- **📁 File Management:**
  - Push single files or entire folders directly to your Android TV box.
  - Pull files from your device to your local computer easily.
- **🖥️ Screen Mirroring:**
  - Launch `scrcpy` with a single click to view and control your TV box directly from your PC.
- **⚙️ Advanced Configurations Manager:**
  - Store WiFi, Stremio, and TiviMate credentials safely in `config.json`.
  - Maintain customized file paths for push operations and uninstallation packages.
- **🤖 Deep Automation Workflows:**
  - Fully automated setup sequences leveraging UIAutomator2.
  - Automates Google Account Logout, WiFi connections, and initial ADB commands.
  - Automated configurations for **Button Remapper**, **Wolf Launcher**, **TiviMate** (login, backup restore, playlist addition), and **Stremio**.
- **🚀 Device Debloating & Shell Commands:**
  - Bulk uninstall predefined packages to clean up your device instantly.
  - Execute custom ADB commands directly from the GUI.

---

## 🛠️ Technologies & Architecture

- **Language:** Python 3.7+
- **GUI Framework:** PyQt5 (Modern, multi-threaded UI with a custom theme manager)
- **Automation Engine:** `uiautomator2` for precise, XPath-based UI interactions on the Android TV.
- **Communication:** Android Debug Bridge (ADB)
- **Screen Mirroring:** `scrcpy` 
- **Threading:** Heavy operations are offloaded to custom `QThread` workers (`APKOperationWorker`, `QuickActionWorker`, etc.) ensuring the UI remains perfectly responsive.

---

## 📂 Project Structure

```text
Android TV Boxes/
├── main.py              # Main GUI application entry point
├── config.json          # Persistent configuration data
├── requirements.txt     # Project dependencies
├── README.md            # This documentation
├── src/                 # Application Source Code
│   ├── automation/      # Workflows (TiviMate, Stremio, Wolf Launcher, etc.)
│   ├── core/            # Core logic (ADB commands, UI handlers, XPaths)
│   ├── gui/             # GUI components, Tabs, Theme Manager, Styles
│   └── workers/         # Background threaded workers for ADB/UIAutomator tasks
└── Files/               # Directory for APKs and backups to push
```

---

## 🚀 How to Use It

### Prerequisites
1. **ADB (Android Debug Bridge):** Installed and available in your system's PATH.
2. **Python 3.7+**
3. **scrcpy:** (Optional but recommended) Required for the Screen Mirroring feature.
4. **Android TV Box:** Must have **Developer Options** and **USB Debugging / Network Debugging** enabled.

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd "Android TV Boxes"
   ```
2. **Set up a virtual environment (Optional but recommended):**
   ```bash
   python -m venv venv
   # On Windows use: venv\Scripts\activate
   # On Linux/Mac use: source venv/bin/activate
   ```
3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

Launch the GUI by running:
```bash
python main.py
```

### Usage Guide
1. **Connect Device:** Ensure your Android TV box is connected via USB or ADB over WiFi. Click the **Refresh** button in the app and select your device from the dropdown.
2. **Configure Settings:** Go to the Configurations tab to set up WiFi passwords, TiviMate/Stremio accounts, paths, and apps to debloat. Click **Save All Configurations**.
3. **Automate:** Head over to the Automation tab or Quick Actions to run individual tasks (e.g., install APKs, restore TiviMate backup, log into Stremio) or execute the entire sequence at once.

---

## 🔐 Privacy & Security Notes

- **Credential Storage:** Your passwords, emails, and playlist URLs are stored locally in plain text within `config.json`. **Do not commit this file to public repositories.**
- **System Apps:** The tool allows uninstalling system apps. Proceed with caution as removing critical system packages can cause bootloops or device instability.
- **Network Traffic:** Interactions with the TV box are completely local over ADB. No external analytics or tracking servers are contacted by the tool.

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

## 📜 License
This project is intended for educational and personal use.

---

## ⚠️ Disclaimer

**Legal & Usage Warning:**
- **No Liability:** The creator(s) and contributor(s) of this tool are not responsible for any damage, data loss, bricked devices, or terms of service violations that may occur from using this software. Use it at your own risk.
- **System Apps:** Uninstalling or disabling system applications can cause severe instability or render your Android TV box inoperable. Please ensure you know exactly what packages you are modifying.
- **Third-Party Services:** This tool interacts with third-party applications and services (e.g., TiviMate, Stremio, Google). The developers of this tool are not affiliated with, endorsed by, or sponsored by any of these third-party services. Ensure your usage complies with their respective Terms of Service.
- **Piracy & Copyright:** This application is a configuration and management utility. It does not provide, host, or distribute copyrighted content, media, or unauthorized streams. Users are solely responsible for the legality of the APKs, playlists, and media they choose to use with this tool.
