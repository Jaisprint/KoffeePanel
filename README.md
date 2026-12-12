# KoffeePanel

A lightweight Android edge panel that gives you quick access to system controls, shortcuts, and useful actions from anywhere on your device.

Instead of navigating through multiple settings menus, simply swipe the edge handle to open your panel!

# ✅ Features

 ⚙️ System Controls

  - Media volume slider
  - Ring volume slider
  - Screen brightness slider
  - Screenshot
  - Lock screen
  - Power menu
  - Auto-rotate toggle
  - Manual screen rotation
  - Flashlight toggle

 🧭 Navigation

  - Back
  - Home
  - Recent apps
  - Notification panel
  - Quick Settings

 🎵 Media Controls

  - Previous track
  - Play / Pause
  - Next track

 📱 App Shortcuts

  - Add installed applications to your edge panel.
  - Launch applications directly from the panel.

 🎨 Customization

  - Enable or disable individual buttons.
  - Choose between left-side and right-side edge handles.
  - Customize which controls appear in the panel.

 📷 Screenshots

  Screenshots coming soon.

 📋 Requirements

  - Android 9.0 (API 28) or newer.
  - Accessibility Service support.
  - Additional Modify System Settings permission for brightness and rotation controls.

 📥 Installation

  1. Download and install the APK.
  2. Open Edge Panel.
  3. Select Turn on Edge Panel (Accessibility).
  4. Find Edge Panel in Android Accessibility settings and enable its service.
  5. Return to the app.
  6. Allow Modify System Settings when prompted.
  7. Configure your preferred controls and shortcuts.

  Once enabled, a small handle appears along the selected screen edge.

  Swipe the handle inward to open the panel.

 🛠️ Building from Source

  Requirements

   - Android Studio
   - Android SDK
   - JDK compatible with Gradle 8.7
   - Android SDK Platform 34

 🔨 Build

 1. Clone the repository:
   
   git clone https://github.com/YOUR_USERNAME/EdgePanel.git

 2. Open the project in Android Studio.

 3. Allow Gradle to synchronize.

 4. Build the APK using:
   
   Build → Build Bundle(s) / APK(s) → Build APK(s)

 The generated APK will be available  under:

 app/build/outputs/apk/debug/

 🔧 Technical Information

   Package name - "com.jay.edge"

   Version - 0.1 Beta

   Codename - Fluffy Cake

   Minimum SDK - SDK 28
   (AndroidPie)

   Target SDK - SDK 33
   (AndroidTiramisu)

   Compile SDK - SDK 34
   (AndroidUpsideDownCake)

   Primary Language - Java

   Secondary Language - Null

   Build system - Gradle

   Android Gradle Plugin - v8.5.2

 🔐 Permissions

  Edge Panel uses Android's Accessibility Service to:

   - Display the edge handle and panel.
   - Perform system navigation actions.
   - Trigger screenshots
   - Trigger the power menu.
   - Display the panel over other apps.

   The Modify System Settings permission  is used for brightness and screen  rotation controls.

   Camera access through Android's
   CameraManager is used to control the
   flashlight.
   
 🛡️ Privacy

 Edge Panel does not collect any user
 data and does not require an internet
 connection

 Application shortcuts are populated
 using Android's launcher activity
 query.

📄 License

 This project uses
 GNU General Public License v3.0.
 (GPL V3.0)

 See the "LICENSE" (LICENSE) file for
 details.

---

KoffeePanel — Your essential Android controls, just one swipe away.
