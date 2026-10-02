# Sprint 2

## Run Prototype

The ParkU prototype can be executed in two ways depending on the available environment.

### Option 1 – Run from source

**Requirements:** JDK 17 and the Android SDK (API 35). Both are included with Android Studio.

Clone the repository:

https://github.com/app-ISIS3510/Kotlin.git


Open the `parku` folder in Android Studio and press **Run**, or build it from the command line:


cd Kotlin/parku
./gradlew installDebug


On Windows use `gradlew.bat installDebug`.

`installDebug` builds the app and installs it on a connected device with USB debugging enabled. To only generate the APK without installing it, run `assembleDebug` instead; the file is created in `app/build/outputs/apk/debug/`.

The first build downloads Gradle and the project dependencies, so it may take several minutes.

### Option 2 – Install the APK

An Android APK is also provided for testing the prototype directly on a mobile device.

APK: https://github.com/app-ISIS3510/Kotlin/releases/tag/APK/ParkU-Kotlin.apk

Since this is a debug build, Play Protect may warn that the developer is not recognized. Choose **Install anyway** to continue.


## Repository

https://github.com/app-ISIS3510/Kotlin

# Back Repository
https://github.com/app-ISIS3510/backend