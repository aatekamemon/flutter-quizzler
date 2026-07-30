# ❓ Flutter Quizzler App

[![Flutter](https://img.shields.io/badge/Flutter-3.44+-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.12+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-blue?style=for-the-badge)](https://flutter.dev)

An interactive trivia quiz application built with Flutter and Dart. Engineered around Object-Oriented Programming (OOP) principles—specifically encapsulation, abstraction, and modular separation of concern between UI and quiz logic.

---

## 📌 Project Overview

**Flutter Quizzler App** presents users with true/false trivia questions, tracks answer accuracy using visual check/cross indicator icons, and displays a completion alert modal upon quiz conclusion using `rflutter_alert`.

---

## ✨ Features

- 🧠 **OOP Encapsulation**: Complete separation of business logic (`QuizBrain`) from UI components.
- 🎯 **True / False Interactivity**: Dedicated True (Green) and False (Red) response buttons.
- 📈 **Dynamic Score Tracker**: Real-time visual feedback list populating check (`Icons.check`) or cross (`Icons.close`) icons based on accuracy.
- 🚨 **Completion Alert Popup**: Integrated `rflutter_alert` modal popup notifying completion and offering a instant reset button.
- 🔒 **Private Data Protection**: Uses Dart's `_` prefix for private property encapsulation preventing direct array mutations.

---

## 💡 Concepts Covered & What I Learned

- **Encapsulation & Abstraction**: Hiding raw data lists inside `QuizBrain` and exposing safe getter methods (`getQuestionText()`, `getCorrectAnswer()`).
- **Data Modeling**: Defining structured Dart classes (`Question`) with `String questionText` and `bool questionAnswer`.
- **List Manipulation & State Updates**: Appending widgets dynamically to score tracking `List<Widget> scoreKeeper`.
- **Third-Party Package Alert Integration**: Triggering customized dialog popups on state completion conditions.

---

## 🧩 Widgets Used

- `StatefulWidget` - Managing question indices and scorekeeper list state.
- `Expanded` - Scaling question text area and response buttons dynamically.
- `TextButton` - True / False interactive action buttons.
- `Icon` - Check mark and close mark icons for answer feedback.
- `Row` - Bottom container holding the dynamic list of scorekeeper icons.
- `Padding` / `SafeArea` - Margins and notch protection for modern screen aspect ratios.

---

## 📸 Screenshots & Demo

| Quiz Screen UI | Completion Alert Modal | Demo GIF |
| :---: | :---: | :---: |
| ![Quiz UI Placeholder](https://via.placeholder.com/300x600.png?text=Quizzler+Quiz+UI) | ![Completion Alert Placeholder](https://via.placeholder.com/300x600.png?text=Quiz+Completion+Alert) | ![Demo GIF Placeholder](https://via.placeholder.com/300x600.png?text=Quizzler+Demo+GIF) |

---

## 🛠️ Technologies Used

- **Framework**: [Flutter](https://flutter.dev)
- **Language**: [Dart](https://dart.dev)
- **Package**: [`rflutter_alert`](https://pub.dev/packages/rflutter_alert) (`^2.0.7`)

---

## 📂 Folder Structure

```
quizzler/
├── android/               # Android native configuration
├── ios/                   # iOS native configuration
├── lib/
│   ├── main.dart          # Main application entry point & UI layout
│   ├── questions.dart     # Question data model class definition
│   └── quiz_brain.dart    # Encapsulated QuizBrain logic controller
├── pubspec.yaml           # Dependencies and package configuration
├── .gitignore             # Flutter git ignore rules
├── LICENSE                # MIT License
└── README.md              # Project documentation
```

---

## ⚙️ Installation & How to Run

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/aatekamemon/flutter-quizzler.git
   cd flutter-quizzler
   ```

2. **Fetch packages**
   ```bash
   flutter pub get
   ```

3. **Run the application**
   ```bash
   flutter run
   ```

---

## 🎯 Learning Objectives

1. Apply Object-Oriented Programming (OOP) concepts within Dart and Flutter.
2. Encapsulate data and prevent uncontrolled state mutations.
3. Manage list states dynamically in response to user events.

---

## 🔮 Future Improvements

- [ ] Fetch trivia questions dynamically from an external REST API (Open Trivia Database).
- [ ] Add multiple-choice options instead of simple True/False binaries.
- [ ] Add a countdown timer per question.

---

## 👤 Author

**Aateka Memon**
- GitHub: [@aatekamemon](https://github.com/aatekamemon)
- Profile: [github.com/aatekamemon](https://github.com/aatekamemon)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
