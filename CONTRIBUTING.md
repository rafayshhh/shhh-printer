# Contributing

Contributions to Shhh Printer are welcome!

## How to contribute
1. Fork this repository.
2. Create a new branch for your feature or fix.
3. Make your changes and commit them with descriptive messages.
4. Push your branch and open a Pull Request.

Please ensure that your code follows the existing style and that you run tests before submitting.

## Build and test

Use JDK 25 for Fabric 26.3. From the repository root in PowerShell, run

```powershell
.\gradlew.bat clean build
```

The wrapper runs the configured tests and writes the mod JAR to `build/libs/` in the Gradle project.

Use the pinned Builder release. Keep the runtime dependency separate and check the production archive for bundled Builder classes.
