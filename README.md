# Flutter Sensor Laboratory Projects 📱🚀

This repository contains a collection of Flutter practical projects focusing on hardware sensor integration, including Motion Tracking, GPS Location, and Light Sensing.

## 📂 Projects Overview

### 1. [TH1 Motion Tracker](./TH1%20Motion%20Tracker)
- **Sensor used:** `UserAccelerometer` (MEMS).
- **Functionality:** Tracks device movement and counts "shakes" using peak detection logic.
- **Key feature:** Real-time acceleration calculation and debounce logic for accurate counting.

### 2. [TH2 GPS Explorer](./TH2%20GPS)
- **Sensors used:** GPS (Geolocator) & Magnetometer.
- **Functionality:** 
  - Retrieves real-time Latitude, Longitude, and Altitude.
  - Digital Compass showing the North heading.
- **Requirement:** Must be tested outdoors for better GPS accuracy.

### 3. [TH3 Light Sensor Meter](./TH3%20Light%20Sensor)
- **Sensor used:** Photodiode (Light Sensor).
- **Functionality:** Measures environmental light intensity in Lux.
- **Key feature:** Dynamic UI theme changing based on light levels (Dark mode triggers when Lux < 50).

---

## 🛠️ Installation & Setup

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed.
- Android Studio / VS Code with Flutter extensions.
- A **physical Android/iOS device** (Sensors are not fully supported on Emulators).

### How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/Flutter-Sensor-Labs.git
   cd Flutter-Sensor-Labs
   ```

2. **Navigate to a specific project:**
   ```bash
   cd "TH1 Motion Tracker" # Or "TH2 GPS", "TH3 Light Sensor"
   ```

3. **Install dependencies:**
   ```bash
   flutter pub get
   ```

4. **Run the app:**
   - Connect your physical device via USB.
   - Enable "USB Debugging" and "Install via USB" (for Xiaomi/Redmi devices).
   - Execute:
     ```bash
     flutter run
     ```

## ⚠️ Important Notes
- **Permissions:** Ensure you grant Location and Physical Activity permissions when prompted.
- **Windows Users:** If you see a "Symlink support" error, please enable **Developer Mode** in Windows Settings.
- **Java Version:** Recommended Java 11 or 17 for the best compatibility with Android Gradle.

---
*Created for Mobile Development Practice Course.*
