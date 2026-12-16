# UsbCameraAndroid

Example Android application for using a UVC (USB Video Class) compatible USB webcam
on Android devices. The project demonstrates connecting the camera through USB,
displaying a full-screen preview, and capturing a PNG photograph.

The project is based on the `UVCCamera`, `libusb`, and `libuvc` libraries and the
Serenegiant common Java modules included in the repository.

## Features

- automatic detection of compatible USB devices;
- Android permission request for accessing the USB camera;
- 1920x1080 MJPEG preview;
- PNG image capture;
- landscape interface;
- automatic app exit 60 seconds after launch;
- shutter sound when taking a picture.

Images are saved in the public `DCIM/USBCamera` directory with a name based on the
date and time.

## Requirements

- Android device with USB On-The-Go (OTG) support;
- UVC-compatible USB webcam;
- OTG cable or adapter, if required;
- Android Studio;
- Android SDK 28;
- Build Tools 29.0.2;
- Android NDK 14.1.3816874;
- JDK 8;
- Gradle Wrapper 6.5.

The native libraries are compiled for the `armeabi-v7a` and `x86` architectures.

> The project uses Android tools and dependencies from 2021. You may need to update
> the Android Gradle Plugin, Gradle, SDK, NDK, and permission/storage APIs to use the
> project with modern Android and Android Studio releases.

## Build

1. Open the repository as an Android Studio project.
2. Install Android SDK 28, Build Tools 29.0.2, and NDK 14.1.3816874.
3. Create a `local.properties` file at the project root:

   ```properties
   sdk.dir=/path/to/android-sdk
   ndk.dir=/path/to/android-ndk-r14b
   ```

   Example for Linux/macOS:

   ```properties
   sdk.dir=/home/user/Android/Sdk
   ndk.dir=/home/user/Android/Sdk/ndk/14.1.3816874
   ```

4. Build the application module:

   ```bash
   ./gradlew assembleDebug
   ```

   On Windows, use:

   ```powershell
   .\gradlew.bat assembleDebug
   ```

The APK is generated in `app/build/outputs/apk/debug/`.

To compile the JNI native libraries from scratch, the Gradle wrapper automatically
runs the `ndkBuild` task from the `libuvccamera` module.

## Usage

1. Connect the webcam to the Android device through OTG.
2. Launch the application.
3. Select the USB camera in the chooser displayed at startup.
4. Grant the USB permission requested by the system.
5. Align the document with the central frame.
6. Press the camera button to capture the image.

The first capture also requests permission to write to external storage.
The app automatically closes about 60 seconds after launch and about 800 ms after
capturing a picture.

## Project Structure

```text
app/                 Android application and MainActivity
libuvccamera/        Java/JNI wrapper for UVC, libusb, and libuvc
usbCameraCommon/     Camera handler, preview widget, and common encoders
gradle/wrapper/      Gradle wrapper
```

Main components:

- `app/src/main/java/com/example/provacameranativa/MainActivity.java`: lifecycle,
  USB, preview, and capture handling.
- `app/src/main/res/layout/activity_main.xml`: preview and control layout.
- `usbCameraCommon/src/main/java/com/serenegiant/usbcameracommon/UVCCameraHandler.java`:
  Java abstraction for the camera and image capture.
- `libuvccamera/src/main/jni/`: native code and NDK configuration.

## Resolution Configuration

The default preview resolution is configured in `MainActivity`:

```java
private static final int PREVIEW_WIDTH = 1920;
private static final int PREVIEW_HEIGHT = 1080;
private static final int PREVIEW_MODE = 1;
```

`PREVIEW_MODE` uses MJPEG format when set to `1`; use `0` for YUYV. Both formats
must be supported by the camera.

## Compatibility Notes

- Android may apply different restrictions to external storage writes depending on
  the system version and target SDK.
- A webcam may not support 1920x1080 or MJPEG. In that case, change the resolution
  and format in the code.
- `MainActivity` sets the exit timeout to 60 seconds and hides some UI indicators
  after startup.
- `DEBUG` is set to `true` and can be disabled for a release build.

## Licenses

Some components are provided by the original UVCCamera library under the Apache 2.0
license. `libjpeg-turbo`, `libusb`, `libuvc`, and the other native components included
in this repository may have their own licenses. Consult the `LICENSE` and README files
in their respective directories before redistributing the application.
