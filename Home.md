# Compose for Desktop Wizard

Welcome to the Compose for Desktop Wizard wiki! This tool helps you generate production-ready Kotlin Compose for Desktop projects with customizable options.


## Content

- Home - this page
- [Architecture](Architecture) - How the generator works
- [Troubleshooting](Troubleshooting) - Common issues and solutions

![screenshot](https://github.com/user-attachments/assets/a8187195-15fe-4a35-ac7a-fe22ce04fe04)

- **[Try the Generator](https://zahid4kh.github.io/compose-for-desktop/)**
- **[Repository](https://github.com/zahid4kh/compose-for-desktop)**

## About Compose for Desktop

Jetbrains Compose for Desktop is a modern UI toolkit for Kotlin that makes building desktop applications straightforward and enjoyable. This wizard simplifies the process of setting up a new project by generating all the necessary files and configurations.

The generated application includes:
- Material Design 3 theming with dark mode support
- Dependency injection with Koin
- MVVM architecture pattern
- Serialization support
- Optional networking and database components

## Generated Project Structure

```text
.
├── build.gradle.kts
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradle.properties
├── gradlew
├── gradlew.bat
├── README.md
├── settings.gradle.kts
└── src
    ├── main
    │   ├── kotlin
    │   │   ├── App.kt
    │   │   ├── AppModule.kt
    │   │   ├── Database.kt
    │   │   ├── Main.kt
    │   │   ├── MainViewModel.kt
    │   │   ├── Models.kt
    │   │   └── theme
    │   │       ├── Color.kt
    │   │       ├── Theme.kt
    │   │       └── Type.kt
    │   └── resources
    └── test
        ├── kotlin
        └── resources
```