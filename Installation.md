# Installation Guide

This guide covers the installation of the Compose for Desktop Wizard desktop client on all supported platforms.

## System Requirements

### Minimum Requirements
- **Java**: 17 or later

## Java Installation

The desktop client requires Java 17 or later. Check your Java version:

```bash
java -version
```

If Java is not installed or version is below 17, download from [Oracle](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).

### Quick Java Installation

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install openjdk-17-jre
```

**Windows:**
Download installer from [Oracle](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) and follow the setup wizard.

## Desktop Client Installation

### Linux Installation

#### Option 1: Debian Package (Recommended)

Download the `.deb` file from the [release page](https://github.com/zahid4kh/compose-for-desktop/releases):

```bash
# Download and install
wget https://github.com/zahid4kh/compose-for-desktop/releases/download/1.0.0/composefordesktop_1.0.0_all.deb
sudo dpkg -i composefordesktop_1.0.0_all.deb

# Fix dependencies if needed
sudo apt install -f
```

**Features of DEB installation:**
- System-wide installation
- Desktop menu integration  
- Application launcher icon
- Automatic file associations
- Clean uninstall via package manager

**To launch after installation:**
```bash
composefordesktop
# Or from your applications menu
```

**To uninstall:**
```bash
sudo apt remove composefordesktop
```

#### Option 2: JAR File

For other Linux distributions or manual installation:

```bash
# Download JAR file
wget https://github.com/zahid4kh/compose-for-desktop/releases/download/1.0.0/composefordesktop-1.0.0.jar

# Run
java -jar composefordesktop-1.0.0.jar
```

### Windows Installation

1. Download `composefordesktop-1.0.0.jar` from [releases](https://github.com/zahid4kh/compose-for-desktop/releases)
2. Open Command Prompt or PowerShell
3. Navigate to download location
4. Run the application:

```cmd
java -jar composefordesktop-1.0.0.jar
```

### macOS Installation

1. Download `composefordesktop-1.0.0.jar` from [releases](https://github.com/zahid4kh/compose-for-desktop/releases)
2. Navigate to download location  
3. Run the application:

```bash
java -jar composefordesktop-1.0.0.jar
```

## Troubleshooting Installation

### Java Not Found
**Error:** `java: command not found` or `Java not installed`

**Solution:** Install Java 17+ and ensure it's in your system PATH:
```bash
# Check Java installation
which java
java -version

# On Linux set JAVA_HOME
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
export PATH=$JAVA_HOME/bin:$PATH
```

## Updates

To update to a newer version:

1. **DEB Package:** Download and install new `.deb` file (will upgrade existing installation)
2. **JAR File:** Download a new JAR file and replace the old one
3. **Check for updates:** Visit [the release page](https://github.com/zahid4kh/compose-for-desktop/releases) for the latest version

## Uninstallation

### Linux (DEB Package)
```bash
sudo apt remove composefordesktop
```

### Linux/Windows/macOS (JAR File)
Simply delete the downloaded JAR file and any created shortcuts.

---

**Need help?** Check the **[Troubleshooting](Troubleshooting)** guide or [create an issue](https://github.com/zahid4kh/compose-for-desktop/issues) on GitHub.