# AR Language Education (AR Dictation)

An Android app that teaches young children to write Korean (Hangul) through dictation.
The child hears a word, writes it on paper and takes a photo of it. The app reads the handwriting with the **Google Cloud Vision API** (OCR) and checks whether it matches the answer. A correct answer unlocks AR (Unity) content as a reward.

## Demo videos

| Demo 1 | Demo 2 |
| :---: | :---: |
| [![Demo 1](https://img.youtube.com/vi/9b9K9Kpz-sM/0.jpg)](https://youtu.be/9b9K9Kpz-sM) | [![Demo 2](https://img.youtube.com/vi/iDAhyhIGHCM/0.jpg)](https://youtu.be/iDAhyhIGHCM) |

## Features

- **Spoken questions**: tapping the speaker button plays the word (e.g. `북극곰` "polar bear", `바나나` "banana").
- **Photo of the handwriting**: take a picture with the camera or pick one from the gallery.
- **Handwriting recognition and marking**: the Cloud Vision API's `DOCUMENT_TEXT_DETECTION` reads the text. The app strips spaces and line breaks, compares the result with the answer and shows `정답입니다` (correct) or `오답입니다` (wrong).
- **Next question**: the next button moves on to the next word.
- **AR reward**: when the answer is correct, a button appears that leads to the AR content. The Unity AR part is not included in this repository.

## How it works

```
Listen ─▶ Write the word on paper ─▶ Take/choose a photo ─▶ Cloud Vision OCR ─▶ Compare with answer ─▶ (if correct) show AR button
```

## Tech stack

| Area | Details |
| --- | --- |
| Platform | Android (minSdk 24, targetSdk 29) |
| Language | Java 8 |
| Build | Gradle 6.7.1, Android Gradle Plugin 4.2.0 |
| Libraries | AndroidX AppCompat, Material Components, Google API Client, Cloud Vision API v1 |

## Project structure

```
app/src/main/
├── java/com/google/sample/cloudvision/
│   ├── MainActivity.java         # Questions, image upload, Vision API call, marking
│   ├── PackageManagerUtils.java  # Reads the app signature (SHA1) for API requests
│   └── PermissionUtils.java      # Camera and storage permissions
├── res/
│   ├── layout/                   # Main screen layout
│   ├── raw/                      # Question audio (banana.mp3, polarbear.mp3)
│   └── drawable*/                # Speaker and next button icons
└── AndroidManifest.xml
```

## Getting started

1. In the [Google Cloud Console](https://console.cloud.google.com/), create a project, enable the **Cloud Vision API** and create an API key.
2. Clone the repository and open it in Android Studio.
   ```bash
   git clone <repository-url>
   ```
3. Add the API key to `local.properties` in the project root. This file is listed in `.gitignore`, so it is never committed.
   ```properties
   CLOUD_VISION_API_KEY=your_api_key
   ```
   At build time the value is exposed to the code as `BuildConfig.CLOUD_VISION_API_KEY`.
4. Connect an Android device with a camera (API 24 or higher) and run the app.

> It is recommended to restrict the API key to Android apps (package name + SHA1 certificate). The app sends the `X-Android-Package` and `X-Android-Cert` headers with each request.

## Adding questions

Add an entry to the `problems` array in `MainActivity.java` and put the matching audio file in `res/raw/`.

```java
new HashMap(){
    {
        put("number", 3);
        put("word", "사과");      // "apple"
        put("sound", R.raw.apple);
    }
}
```

## Credits

- Based on Google's [Cloud Vision Android sample](https://github.com/GoogleCloudPlatform/cloud-vision/tree/master/android) (Apache License 2.0).
