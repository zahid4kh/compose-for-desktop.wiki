# Compose for Desktop Wizard

Welcome to the Compose for Desktop Wizard wiki! This tool helps you generate production-ready Kotlin Compose for Desktop projects with customizable options.


## Content

- [Architecture Overview](Architecture) - How the generator works
- [Adding Dependencies](Adding-Dependencies) - How to add new dependency options
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Contributing](Contributing) - How to contribute to this project

![wizard screenshot](https://github.com/user-attachments/assets/9060fb48-b94f-43b5-b7dd-ad07e9628543)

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