<p align="center">
  <img src="./assets/komonita.png" width="80" height="80" alt="Komonita">
</p>

<h1 align="center">Komonita</h1>

<p align="center">
  On-device AI for Android. Chat, read text in photos, and ask questions about PDFs.<br>
  <strong>English</strong> · <a href="./README.ko.md">한국어</a>
</p>

## [Download the Android APK](https://github.com/Komonita/android/releases/latest)

On the latest release page, select **komonita.apk** under **Assets**.

**3.3.12 · 17.7 MB · ARM64**　[Checksum](./SHA256SUMS) · [App license](./LICENSE) · [Models and open source](./THIRD_PARTY_NOTICES.md)

The first time you open Komonita, the app downloads **about 9.23 GB** of model files. Use Wi-Fi and have at least 10 GB of free storage available. Once setup is complete, you can chat and work with photos and documents offline.

## Try it

| Task | Example |
| --- | --- |
| Check a receipt | Attach a photo and ask “List the items and prices in a table. Does the total add up?” |
| Review a document | Attach a PDF or text file and ask “Which documents do I need to submit, and when are they due?” |
| Read a scene | “What does the sign say, and what’s immediately to its left?” |
| Ask a follow-up | In the same chat, ask “Translate that summary into Korean.” |

Choose **Fast Answer** for everyday questions or **Thinking Mode** for problems with several steps. You can also use the microphone or enable web search for recent information. Check important details such as dates and prices against the original.

## Install or update

1. Open the [latest release](https://github.com/Komonita/android/releases/latest) and download **komonita.apk** from **Assets**. Open the file on your Android device.
2. Install the app, then choose Korean or English.
3. Tap **Start Download**, review the size and tap **Download**. Komonita retrieves the [model packs from Hugging Face](https://huggingface.co/DELIQuant/komonita-models). If the download stops, reopen the app to resume.

**Updating an existing installation?** Open a new APK signed with the same key and choose Update. Uninstalling or clearing app data can remove local chats and downloaded models.

### Compatibility

- Android 8.0 or later with 64-bit ARM app support (`arm64-v8a`).
- This build uses ARMv8.2-A with FP16 and Dot Product instructions. Some older 64-bit devices may be incompatible.
- 8 GB of RAM or more is recommended. Installation and startup were tested on a Galaxy S23 (SM-S911N).

### Network use and chat history

Komonita stores chat history and generates answers on your device. **Web search is off by default.** When enabled, it sends search terms derived from your question to external search services and visits pages from the results. For sensitive material, select **Web Search → Search Off**.

### Changes in 3.3.12

- When the main model starts downloading for the first time, Komonita requests the headers of `config.json` once for Hugging Face download statistics. The request includes no chats or device identifiers. If it fails, the download continues.

<details>
<summary>Verify the APK and signing certificate</summary>

| Item | Value |
| --- | --- |
| Package | `com.komonita.ai` |
| Version | `3.3.12-Komonita` (66) |
| APK SHA-256 | `32c499968f7aa126c5c03aab43cc03b40581ab3d3c40871e9e9f2db9b509ccb0` |
| Signing certificate SHA-256 | `04a5a0b2caebc0df949e8a53bc0c60e38c1514bb0c42b60d2dd90ca6adf98b53` |

In Windows PowerShell, run `Get-FileHash .\komonita.apk -Algorithm SHA256` and compare the result to the **APK SHA-256** value above.

</details>

## Contact

If you have any requests or questions, please email us at `core@orbitaldm.com`!

## License

© 2026 DELIQuant. The [app license](./LICENSE) applies to the original portions of Komonita and its engine. This repository distributes the Android installer. Source code for the app and quantization tools is not included.

See [third-party notices](./THIRD_PARTY_NOTICES.md) for the four upstream models, changes to the model files, and the terms for libraries and fonts.
