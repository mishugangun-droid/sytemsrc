# System Client

Fabric client mod for Minecraft **1.21.4**.

## Requirements

- JDK 21
- Git
- Internet access for Gradle dependency resolution

## Build locally

Linux / macOS:
```bash
./gradlew build
```

Windows:
```bat
gradlew.bat build
```

The distributable JAR is written to `build/libs/`.

## GitHub Actions

Push the repository to GitHub. The workflow at `.github/workflows/build.yml` builds the project and uploads the JAR as an Actions artifact.

## Project notes

- Minecraft: 1.21.4
- Yarn mappings: 1.21.4+build.8
- Fabric Loader: 0.16.10
- Fabric API: 0.114.0+1.21.4
- Java: 21

This repository is a cleaned source export. Generated `.gradle/`, `build/`, and IDE files are intentionally excluded.
