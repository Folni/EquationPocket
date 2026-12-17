# EquationPocket

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-purple.svg)](https://kotlinlang.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**EquationPocket** is an advanced native Android application designed for STEM students, educators, and engineers to organize, evaluate, and plot mathematical equations efficiently. Powered by a Computer Algebra System (CAS) engine, real-time OCR camera scanning, and dynamic graph plotting, EquationPocket simplifies symbolic and numeric calculations on mobile devices.

---

## 🌟 Key Features

- 📁 **Folder (Pocket) Management**
  - Organize equations into custom categorized folders (e.g., Physics, Calculus, Linear Algebra).
  - Quick options to favorite, edit, copy, or share equations and entire folders via encoded strings.

- 🧮 **Symbolic CAS Solver (Symja Engine)**
  - Dynamic multi-variable equation evaluation.
  - Automatic identification of unknown variables.
  - Support for advanced calculus: **derivatives**, **integrals**, **limits**, and **summations**.
  - High-precision decimal evaluation and scientific notation toggling.

- 📷 **OCR Camera Scanner (Google ML Kit + CameraX)**
  - Scan handwritten or printed mathematical expressions directly using the device camera.
  - Smart post-processing for exponent recognition (`x²`, `x³`) and equation formatting.

- 📊 **Dynamic Function & History Graphing**
  - Interactive line charts powered by MPAndroidChart.
  - Variable selection for X-axis plotting.
  - Support for linear and logarithmic scale representations.
  - Full calculation history tracking.

- ⌨️ **Custom Scientific Math Keyboard**
  - In-app soft keyboard with dedicated tabs for digits, Greek symbols (`Δ`, `π`, `α`, `θ`, `Ω`), and advanced calculus operators (`D`, `∫`, `lim`, `Sum`).

- 📖 **Built-in Formula Cheat Sheet**
  - Quick reference guide for supported mathematical operators, functions, and syntax rules.

---

## 🏗️ Architecture & Tech Stack

EquationPocket is built following modern Android development best practices and Clean Architecture principles.

* **Language**: [Kotlin](https://kotlinlang.org/)
* **Architecture Pattern**: MVVM / Single-Activity with Jetpack Navigation
* **UI Components**: Material Design 3, ViewBinding, ConstraintLayout, RecyclerView, DrawerLayout
* **Database & Persistence**: [Room Database](https://developer.android.com/training/data-storage/room) with Kotlin Flow & Coroutines
* **CAS Engine**: [Symja CAS (org.matheclipse)](https://github.com/axkr/symja_android_library)
* **Camera & OCR**: [CameraX](https://developer.android.com/training/camerax) & [Google ML Kit Text Recognition](https://developers.google.com/ml-kit/vision/text-recognition)
* **Plotting & Charts**: [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart)
* **Asynchronous Programming**: Kotlin Coroutines & Flow

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio**: Ladybug / 2024.2+ recommended
- **JDK**: Version 17+
- **Min SDK**: API Level 26 (Android 8.0)
- **Target SDK**: API Level 34 / 35 (Android 14/15)

### Installation & Build

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/EquationPocket.git
   cd EquationPocket
   ```

2. **Open in Android Studio**:
   Open the project folder in Android Studio and let Gradle synchronize dependencies.

3. **Build the Application**:
   Run the assembly task via Gradle wrapper or Android Studio UI:
   ```bash
   ./gradlew assembleDebug
   ```

4. **Run Unit Tests**:
   ```bash
   ./gradlew testDebugUnitTest
   ```

---

## 🛠️ Usage Guide

1. **Create a Folder (Pocket)**: Click the `+` Floating Action Button on the main screen to create a new topic folder (e.g., *Physics 1*).
2. **Add Equations**: Open a folder and add equations manually or using the custom math keyboard. Alternatively, click **Scan** to capture a printed formula via camera OCR.
3. **Solve**: Tap on any equation to launch the **Solver**. Leave any single variable blank, enter values for known variables, and press **Calculate**.
4. **Plot Graphs**: Perform multiple calculations with varying parameters, view calculation history, and click **Plot Graph** to visualize function relationships.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
