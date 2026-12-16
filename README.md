# UsbCameraAndroid

Applicazione Android di esempio per usare una webcam USB compatibile UVC (USB Video
Class) su dispositivi Android. Il progetto mostra il collegamento della fotocamera
tramite USB, l'anteprima a schermo intero e la cattura di una fotografia PNG.

Il progetto è basato sulle librerie `UVCCamera`, `libusb`, `libuvc` e sui moduli
Java comuni Serenegiant inclusi nel repository.

## Funzionalità

- rilevamento automatico delle periferiche USB compatibili;
- richiesta del permesso Android per accedere alla fotocamera USB;
- anteprima MJPEG a 1920x1080;
- acquisizione di immagini PNG;
- interfaccia in modalità landscape;
- chiusura automatica dell'app dopo 60 secondi dall'avvio;
- feedback sonoro al momento dello scatto.

Le immagini vengono salvate nella cartella pubblica `DCIM/USBCamera` con nome basato
sulla data e sull'ora.

## Requisiti

- dispositivo Android con supporto USB On-The-Go (OTG);
- webcam USB compatibile UVC;
- cavo o adattatore OTG, se necessario;
- Android Studio;
- Android SDK 28;
- Build Tools 29.0.2;
- Android NDK 14.1.3816874;
- JDK 8;
- Gradle Wrapper 6.5.

Le librerie native sono compilate per le architetture `armeabi-v7a` e `x86`.

> Il progetto usa strumenti Android e dipendenze del 2021. Potrebbe essere necessario
> aggiornare Android Gradle Plugin, Gradle, SDK, NDK e API di permessi/storage per
> usare il progetto con le versioni moderne di Android e Android Studio.

## Compilazione

1. Aprire il repository come progetto Android Studio.
2. Installare Android SDK 28, Build Tools 29.0.2 e NDK 14.1.3816874.
3. Creare un file `local.properties` nella radice del progetto:

   ```properties
   sdk.dir=/percorso/android-sdk
   ndk.dir=/percorso/android-ndk-r14b
   ```

   Esempio su Linux/macOS:

   ```properties
   sdk.dir=/home/user/Android/Sdk
   ndk.dir=/home/user/Android/Sdk/ndk/14.1.3816874
   ```

4. Compilare il modulo applicazione:

   ```bash
   ./gradlew assembleDebug
   ```

   Su Windows usare:

   ```powershell
   .\gradlew.bat assembleDebug
   ```

L'APK viene generato in `app/build/outputs/apk/debug/`.

Per compilare da zero le librerie native JNI, il wrapper Gradle avvia automaticamente
il task `ndkBuild` del modulo `libuvccamera`.

## Utilizzo

1. Collegare la webcam al dispositivo Android tramite OTG.
2. Avviare l'applicazione.
3. Selezionare la fotocamera USB nella finestra di scelta mostrata all'avvio.
4. Concedere il permesso USB richiesto dal sistema.
5. Allineare il documento con il riquadro centrale.
6. Premere il pulsante della fotocamera per acquisire l'immagine.

Al primo scatto viene richiesto anche il permesso di scrittura sulla memoria esterna.
L'app si chiude automaticamente circa 60 secondi dopo l'apertura e circa 800 ms dopo
lo scatto.

## Struttura del progetto

```text
app/                 Applicazione Android e MainActivity
libuvccamera/        Wrapper Java/JNI per UVC, libusb e libuvc
usbCameraCommon/     Handler camera, widget di anteprima ed encoder comuni
gradle/wrapper/      Wrapper Gradle
```

Componenti principali:

- `app/src/main/java/com/example/provacameranativa/MainActivity.java`: gestione del
  ciclo di vita, USB, anteprima e cattura.
- `app/src/main/res/layout/activity_main.xml`: layout dell'anteprima e dei controlli.
- `usbCameraCommon/src/main/java/com/serenegiant/usbcameracommon/UVCCameraHandler.java`:
  astrazione Java per la fotocamera e l'acquisizione.
- `libuvccamera/src/main/jni/`: codice nativo e configurazioni NDK.

## Configurazione della risoluzione

La risoluzione di anteprima predefinita è configurata in `MainActivity`:

```java
private static final int PREVIEW_WIDTH = 1920;
private static final int PREVIEW_HEIGHT = 1080;
private static final int PREVIEW_MODE = 1;
```

`PREVIEW_MODE` usa il formato MJPEG quando vale `1`; usare `0` per YUYV. Entrambi i
formati devono essere supportati dalla fotocamera.

## Note sulla compatibilità

- Android può applicare restrizioni diverse alle operazioni di scrittura esterna
  a seconda della versione del sistema e del target SDK.
- Una webcam potrebbe non supportare 1920x1080 oppure MJPEG: in tal caso modificare
  risoluzione e formato nel codice.
- `MainActivity` imposta il timeout di uscita a 60 secondi e disabilita alcune
  indicazioni UI dopo l'avvio.
- `DEBUG` è impostato a `true` e può essere disattivato per una build di rilascio.

## Licenze

Alcuni componenti sono forniti dalla libreria UVCCamera originale con licenza Apache
2.0. `libjpeg-turbo`, `libusb`, `libuvc` e gli altri componenti nativi inclusi possono
avere licenze proprie: consultare i file `LICENSE` e i README presenti nelle rispettive
cartelle prima di redistribuire l'applicazione.
