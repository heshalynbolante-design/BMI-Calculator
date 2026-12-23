# 📱 BMI Calculator (Android App)

An interactive, lightweight Android application built in Android Studio that calculates a user's Body Mass Index (BMI) and categorizes their health status using standard medical formulas.

---

## 🎯 Project Objective
To build a responsive, user-friendly mobile utility app that applies core Android development concepts—including UI layout design, user input validation, event handling, and conditional logic—to provide instant health feedback.

---

## ✨ Key Features
* **Instant BMI Calculation:** Computes accurate BMI scores in real time based on user-entered height and weight.
* **Unit Flexibility:** Supports Metric (`kg` / `cm`) and Imperial (`lbs` / `ft & in`) measurement units. *(Remove if your app only uses one system)*
* **Health Category Classification:** Automatically classifies the calculated BMI into standard tiers with color-coded visual indicators:
  * **Underweight:** `< 18.5`
  * **Normal Weight:** `18.5 – 24.9`
  * **Overweight:** `25.0 – 29.9`
  * **Obesity:** `≥ 30.0`
* **Input Validation:** Prevents app crashes by catching empty fields, zeros, or invalid numerical inputs with clear user prompts.
* **Responsive Layout:** Adapts cleanly across various Android screen sizes and orientations.

---

## 🛠️ Tech Stack & Tools
* **IDE:** Android Studio
* **Language:** Java / Kotlin *(Keep whichever one you used)*
* **UI / Layout:** XML, Material Design Components (`ConstraintLayout` / `LinearLayout`)
* **Testing:** Android Virtual Device (AVD) Emulator / Physical Android Device
* **Version Control:** Git & GitHub

---

## 📸 Screenshots
> *Tip: Upload screenshots of your app to a folder (e.g., `/screenshots`) in your repository and update the links below.*

| Input Screen | Result Screen |
| :---: | :---: |
| ![Input Screen](screenshots/input_screen.png) | ![Result Screen](screenshots/result_screen.png) |

---

## 🚀 How to Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Open in Android Studio:**
   * Launch Android Studio and select **File > Open**.
   * Navigate to the cloned project folder and click **OK**.
3. **Sync Gradle:**
   * Allow Android Studio to download dependencies and complete the Gradle build.
4. **Run the App:**
   * Select an Android Virtual Device (AVD) or connect a physical device via USB debugging, then click **Run (`Shift + F10`)**.

---

## 🧠 Skills Demonstrated
* Managing Android `Activity` lifecycles and UI event listeners (`OnClickListener`).
* Designing intuitive interfaces using XML views (`EditText`, `TextView`, `Button`, `RadioGroup`).
* Implementing mathematical formulas, unit conversions, and conditional branching.
* Debugging and testing mobile layouts across multiple device configurations.

---

## 🔮 Future Enhancements
* [ ] Add local storage (`Room` or `SharedPreferences`) to track BMI history over time.
* [ ] Include age and gender parameters for tailored insights.
* [ ] Add a Dark Mode theme toggle.

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
