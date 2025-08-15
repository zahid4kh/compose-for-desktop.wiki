# Compose for Desktop Wizard

Welcome to the Compose for Desktop Wizard wiki! This tool helps you generate production-ready Kotlin Compose for Desktop projects with customizable options.

## Available Versions

### Web Client
- **[Try the Web Generator](https://composefordesktop.vercel.app/)** - No installation required
- Browser-based interface with instant project generation
- Perfect for quick project setup and evaluation

### Desktop Client
- **[Download Desktop Client](https://github.com/zahid4kh/compose-for-desktop/releases)** - Native application
- Advanced features with real-time preview
- Icon management and enhanced configuration options
- See **[Desktop Client Guide](Desktop-Client-Guide)** for usage instructions

![Web Interface](https://github.com/user-attachments/assets/0501c3f7-add9-4908-a51f-def546f6911b)

## Getting Started

1. **[Installation Guide](Installation)** - Setup instructions for desktop client
2. **[Desktop Client Guide](Desktop-Client-Guide)** - How to use the desktop application
3. **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## About Compose for Desktop

Jetbrains Compose for Desktop is a modern UI toolkit for Kotlin that makes building desktop applications straightforward and enjoyable. This wizard simplifies the process of setting up a new project by generating all the necessary files and configurations.

## Generated Project Features

The generated application includes:
- Material Design 3 theming with dark mode support
- Dependency injection with Koin
- MVVM architecture pattern
- Kotlin serialization support
- Optional networking and database components
- Cross-platform native distributions
- Advanced Linux desktop integration

## Generated Project Structure

```text
.
├── build.gradle.kts
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradle.properties
├── gradlew
├── gradlew.bat
├── README.md
├── settings.gradle.kts
└── src
    ├── main
    │   ├── kotlin
    │   │   ├── App.kt
    │   │   ├── AppModule.kt
    │   │   ├── Database.kt
    │   │   ├── Main.kt
    │   │   ├── MainViewModel.kt
    │   │   ├── Models.kt
    │   │   └── theme
    │   │       ├── Color.kt
    │   │       ├── Theme.kt
    │   │       └── Type.kt
    │   └── resources
    └── test
        ├── kotlin
        └── resources
```

## Quick Links

- **[Repository](https://github.com/zahid4kh/compose-for-desktop)** - Source code and issues
- **[Releases](https://github.com/zahid4kh/compose-for-desktop/releases)** - Download desktop client
- **[Web Generator](https://composefordesktop.vercel.app/)** - Try online version
- **[Wiki](https://github.com/zahid4kh/compose-for-desktop/wiki)** - Complete documentation