[StickerRecovery-README.md](https://github.com/user-attachments/files/35462611/StickerRecovery-README.md)
# 🧩 Sticker Recovery

Find accessible WebP stickers and create packs for WhatsApp and WhatsApp Business.

> 🚧 **Prototype:** The debug APK builds successfully, but scanning and WhatsApp import still need device testing.

## ✨ Features

- 📂 Scan a selected folder and its subfolders.
- 🧹 Remove exact duplicates within a scan.
- 🎞️ Separate static and animated sticker packs.
- 🔎 Search and preview packs.
- 🌗 Use light and dark themes.
- 📦 Create, add and delete app-created packs.
- 📴 Work offline; the app declares no internet permission.
- 🔒 Read selected files without changing the originals.

## 🚀 How to use

1. Install the debug APK on Android 6.0 or newer.
2. Open the app and tap **Choose folder & scan**.
3. Select an accessible folder containing WebP stickers.
4. Wait for the scan to create packs.
5. Tap **Add to WhatsApp** and follow the prompts.
6. Next time, tap **Scan last selected folder** to reuse access.

💡 If Android blocks access to a WhatsApp folder, select an accessible copy of the files instead.

## 🛡️ Privacy

- The app processes selected files offline and requests folder access through Android's picker.
- Original files are read only; deleting a pack removes app-created copies.
- No malicious behavior was identified in the source reviewed for these features. This is not an independent security certification; review the source and scan the APK before distribution.

## 🛠️ Build

Install **JDK 17** and **Android SDK 35**, then run in the project folder:

```powershell
.\gradlew.bat assembleDebug
```

📍 APK: `app/build/outputs/apk/debug/app-debug.apk`

## ⚠️ Limitations

- Permanently deleted stickers and WhatsApp favourites cannot be restored by this app.
- WhatsApp may reject packs: animation duration and all sticker requirements are not fully validated.
- Repeated scans can create duplicate packs. Individual sticker selection and animated playback need further work.
- The APK signature was verified, but device tests and full Android lint validation remain outstanding.

## 📚 References

- [WhatsApp Stickers — official integration repository](https://github.com/WhatsApp/stickers)
- [Material Design](https://m3.material.io/)

## 📄 License

No project license has been specified. Add one before inviting reuse or redistribution. Dependencies have their own licenses.
