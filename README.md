# 🧮 Quiculator

**A slim, lightweight, and straight-to-the-point calculation app built with Flutter**

Quiculator is my take on creating a clean, efficient calculator app that focuses on simplicity and performance. No bloat, no unnecessary features - just pure calculation power with a beautiful dark theme interface.

## 📱 Screenshots

| Empty State | Calculator in Action |
|-------------|---------------------|
| ![Empty Calculator](screenshots/empty.png) | ![Calculator Example](screenshots/example.png) |

## ✨ Features

- **Clean Dark UI**: Modern dark theme that's easy on the eyes
- **Responsive Design**: Adapts beautifully to different screen sizes
- **Smart Input Handling**: Intelligent operator replacement and input validation
- **Real-time Calculations**: Instant computation using function tree parsing
- **Gesture Support**: Smooth touch interactions with visual feedback
- **Error Handling**: Robust calculation engine that handles edge cases

## 🛠️ Tech Stack

- **Framework**: Flutter 3.0.6+
- **State Management**: Provider Pattern
- **Calculation Engine**: function_tree package for expression parsing
- **UI Components**: Custom widgets with Material Design
- **Architecture**: Clean separation of concerns with provider-based state management

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (>=3.0.6 <4.0.0)
- Dart SDK
- Android Studio / VS Code
- Android/iOS device or emulator

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd quiculator
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

## 📁 Project Structure

```
lib/
├── constants/
│   └── colors.dart          # App color scheme and theme constants
├── provider/
│   └── cal_provider.dart    # Calculator logic and state management
├── screens/
│   ├── home_screen.dart     # Main calculator interface
│   └── widgets_data.dart    # Button configuration and layout data
├── widgets/
│   ├── TextFeild.dart       # Custom input display widget
│   ├── button1.dart         # Standard calculator button component
│   └── cal_button.dart      # Special equals button component
└── main.dart                # App entry point and configuration
```

## 🎯 Key Components

### Calculator Provider (`cal_provider.dart`)
- Handles all calculation logic and state management
- Implements smart operator replacement to prevent consecutive operators
- Uses function_tree package for safe expression evaluation
- Manages text controller and cursor positioning

### Custom Widgets
- **CustomTextField**: Read-only input field with custom styling and cursor support
- **Button1**: Reusable calculator button with customizable colors and actions
- **Button2**: Special equals button with distinct styling and behavior

### Color Scheme
- **Background**: Pure black for minimal eye strain
- **Primary**: Dark gray (#212224) for button containers
- **Secondary**: Blue accent (#317AF7) for operators and special functions
- **Secondary2**: Darker gray (#26282D) for app bar and button backgrounds

## 🔧 Features in Detail

### Smart Input Handling
The calculator intelligently handles operator input by replacing consecutive operators rather than appending them, preventing calculation errors.

### Expression Evaluation
Uses the `function_tree` package to safely parse and evaluate mathematical expressions, supporting:
- Basic arithmetic (+, -, ×, ÷)
- Percentage calculations (%)
- Decimal operations
- Parentheses support (through expression parsing)

### Responsive Layout
The UI adapts to different screen sizes using MediaQuery, ensuring consistent experience across devices.

## 🤝 Contributing

Feel free to fork this project and submit pull requests. I'm always open to improvements and new features that align with the app's philosophy of simplicity and efficiency.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- function_tree package contributors for the calculation engine
- Material Design team for the design principles

---

**Built with ❤️ using Flutter**

*Quiculator - Because sometimes you just need to calculate things quickly and beautifully.*
