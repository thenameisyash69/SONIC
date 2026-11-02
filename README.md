<a name="top"></a>

<p align="center">
  <img src="assets/sonic-banner.svg" width="100%" alt="SONIC. Your voice. Your phone. Your language. An Android voice assistant with Gemini Live and Roman-letter messages.">
</p>

<p align="center">
  <strong>An Android assistant for everyday phone actions, AI conversations, and messages in your own words.</strong>
</p>

<p align="center">
  <a href="https://github.com/thenameisyash69/SONIC/releases"><img src="assets/button-download.svg" width="208" height="48" alt="Download SONIC"></a>
  <a href="#quick-start"><img src="assets/button-setup.svg" width="176" height="48" alt="Set up SONIC"></a>
  <a href="https://github.com/thenameisyash69/SONIC/issues"><img src="assets/button-feedback.svg" width="176" height="48" alt="Report an issue"></a>
</p>

<p align="center">
  <a href="#meet-sonic">Features</a> &nbsp; / &nbsp;
  <a href="#download">Downloads</a> &nbsp; / &nbsp;
  <a href="#your-language-in-roman-letters">Languages</a> &nbsp; / &nbsp;
  <a href="#permissions">Permissions</a> &nbsp; / &nbsp;
  <a href="#privacy">Privacy</a> &nbsp; / &nbsp;
  <a href="#help">Help</a>
</p>

---

## Meet SONIC

SONIC brings voice conversations and supported phone actions into one Android app. Use your own Gemini API key for cloud AI and Live voice, or choose an Android speech mode for supported local actions.

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="assets/icon-voice.svg" width="36" height="36" alt=""><br><br>
      <strong>Talk naturally</strong><br><br>
      Have spoken conversations with Gemini Live. Compatible AI models are selected automatically.
    </td>
    <td width="33%" valign="top">
      <img src="assets/icon-phone.svg" width="36" height="36" alt=""><br><br>
      <strong>Get things done</strong><br><br>
      Open apps, find contacts, start calls, search, control supported media, and adjust phone settings.
    </td>
    <td width="33%" valign="top">
      <img src="assets/icon-words.svg" width="36" height="36" alt=""><br><br>
      <strong>Keep your own words</strong><br><br>
      Dictate messages and text in Roman letters while keeping the language you spoke.
    </td>
  </tr>
</table>

| Also inside | What you can do |
| :--- | :--- |
| Messaging and typing | Compose WhatsApp messages and SMS, and dictate into supported text fields. |
| Requested screen control | Read, tap, type, and scroll through supported app screens with the required access enabled. |
| Music and search | Request music in supported apps such as Spotify, search YouTube, and hand searches to your browser. |
| Everyday utilities | Ask for battery information, calculate, and use supported alarm, camera, and maps actions. |
| Assistant shortcuts | Select SONIC for your phone's supported digital assistant shortcuts. |

Feature availability depends on your Android version, device, permissions, installed apps, and their current layouts. Some actions open another app for you to finish.

## Download

**Current release: SONIC 1.0** &nbsp; | &nbsp; **Android 8.0+** &nbsp; | &nbsp; **APK: 56.6 MB**

Open [Releases](https://github.com/thenameisyash69/SONIC/releases), expand **Assets**, and download **`SONIC-1.0-release.apk`** on your phone.

| Release asset | What it contains | Needed to install? |
| :--- | :--- | :---: |
| **`SONIC-1.0-release.apk`** | The signed Android app. | **Yes** |
| `SHA256SUMS.txt` | A checksum for verifying the APK download. | Optional |
| Source code (zip) | GitHub's automatic archive of this repository's files. | No |
| Source code (tar.gz) | The same repository archive in another format. | No |

This repository is for downloads and documentation. GitHub's automatic archives contain the files committed here; they do not extract source code from the APK. While the repository is private, downloaders must sign in with a GitHub account that has repository access.

<details>
<summary><strong>Verify the version 1.0 APK</strong></summary>

The SHA-256 checksum of `SONIC-1.0-release.apk` is:

```text
225fcd4142c29e8e7f2292108dd604ee22f11cb99a8b0fb95cb38f6b8fe6d413
```

On Windows, open PowerShell in the download folder and run:

```powershell
Get-FileHash -LiteralPath .\SONIC-1.0-release.apk -Algorithm SHA256
```

Compare the result with the checksum above. Letter case does not matter.

</details>

## Quick start

1. **Install the APK.** Open the downloaded file on an Android 8.0 or newer phone. If Android asks, enable **Allow from this source** for the browser or file manager opening the file, then return and tap **Install**.

2. **Review permissions.** Open SONIC and tap **ALLOW ALL PERMISSIONS**. Review each Android prompt. Microphone access enables voice; contacts and phone access enable calling features; notifications show listening status. Tap **START TALKING**, or **CARRY ON ANYWAY** if you skipped a permission.

3. **Open SONIC settings.** Tap the **ONLINE / OFFLINE** button at the top right of the main screen.

4. **Create your Gemini API key.** Open [Google AI Studio](https://aistudio.google.com/apikey), sign in, and choose **Create API key**. Select or create a project if asked. Copy your key. Each user should use their own key.

5. **Connect cloud AI.** In SONIC, go to **2. AI CONNECTION**, enable **Cloud AI**, paste your key, and tap **SAVE & CONNECT**. Wait for **Connected to Gemini**. SONIC chooses compatible models automatically; Live audio is checked when listening starts.

6. **Enable screen actions if you want them.** Under **3. PERMISSIONS & SHORTCUTS**, tap **MANAGE** beside **Screen control** and enable SONIC in Android Accessibility settings. Return to SONIC and enable **Read the screen** under **1. CONVERSATION**. Both settings are needed for reading and interacting with other app screens.

7. **Start a conversation.** Choose **Live** under **Conversation mode**, tap **BACK**, and tap the large glowing circle. To keep listening, enable **Continuous listening**. After listening has started, the wake phrase is **"Wake up Sonic."**

**Preferred speaking order: English first, Hindi / Hinglish second, then the other configured languages.**

Cloud AI and Live voice require internet access and an API key with available Gemini quota. Google's usage limits and any applicable charges still apply. To use supported local actions without Gemini, turn off **Cloud AI** and select **Offline** or **Android Continuous**. Android's speech service may still need a network connection.

**Try a simple first command:**

| Say | Purpose |
| :--- | :--- |
| "Open YouTube" | Open an installed app. |
| "What is my battery percentage?" | Check your phone's battery. |
| "What is 24 times 7?" | Calculate an answer. |
| "Play Varman Theme on Spotify" | Request music in Spotify. |

## Your language, in Roman letters

**Speak in your language. Keep its words. Write them with English letters.**

| Speaking preference | Language |
| :---: | :--- |
| **1 - First preference** | **English** |
| **2 - Next preference** | **Hindi / Hinglish** |
| **3 - Other options** | Other configured languages, including Marathi, Gujarati, Tamil, and more. |

This is the recommended order for getting started with voice commands. Recognition quality still depends on the phone, speech provider, language, and surrounding noise.

SONIC normalizes dictated messages and typed text into Roman letters while retaining the spoken language. For example:

| Spoken language | Message or typed text |
| :--- | :--- |
| Hindi / Hinglish | `kya kar rahe ho` |
| Marathi | `kay zhala` |
| English | `what are you doing?` |

The Hindi example stays Hindi in Roman letters. It is not translated into an English sentence. Contact identities and app targets are handled separately so their lookup is preserved.

<details>
<summary><strong>See the configured languages</strong></summary>

English, Hindi, Marathi, Urdu, Gujarati, Bengali, Tamil, Telugu, Punjabi, Marwari, Kannada, Malayalam, Kashmiri, Assamese, Odia, Nepali, Konkani, Sindhi, Maithili, Dogri, Sanskrit, Manipuri, Bodo, and Santali.

These are configured language profiles, not a guarantee of equal speech accuracy across every language. Recognition, available voices, and Roman spelling depend on the language, speech provider, and phone.

</details>

## Permissions

Enable the access needed for the features you use. You can change Android permissions later in your phone's settings.

| Access | What it enables |
| :--- | :--- |
| Microphone | Voice commands and conversations. |
| Contacts | Finding saved contacts by name for calls and messages. |
| Phone / Calls | Placing a requested call. |
| Notifications | Showing SONIC's listening notification. |
| Accessibility + Read the screen | Requested screen reading, taps, typing, and navigation. |
| Notification access | Detecting supported media playback and what is playing. |
| Display over other apps | Showing SONIC's listening glow over another app. |
| Modify system settings | Changing screen brightness. |

**Optional shortcut:** In SONIC settings, tap **SET ASSISTANT** to select SONIC as your digital assistant. Use the **Power-button shortcut** option if your phone supports it. Button behavior varies by manufacturer.

## Privacy

Your choices determine which features can access the microphone, screen, and cloud services.

- **Your own API key.** The release has no shared developer key. Saved credentials are encrypted using Android Keystore and are sent to Google for API authentication.
- **Live audio goes to Gemini while listening.** This includes time spent waiting for the wake phrase. Stop listening to end microphone streaming.
- **Cloud requests can contain task context.** Requests, relevant conversation context, action results, and relevant message or contact details may be sent to Gemini. SONIC does not upload your entire address book.
- **Screen access is optional.** Deep Analyze sends the current screenshot to Gemini when cloud AI is enabled. Cloud replies may also use screen text relevant to your request.
- **Local speech depends on your phone.** Android's recognition service may use a network connection. SONIC has no app-owned analytics; included SDKs and other services have their own data policies.
- **Keep your key available for a new installation.** App data is excluded from Android cloud backup and device transfer. Uninstalling SONIC or clearing its data removes saved settings and credentials.

Read the [full privacy policy](PRIVACY.md) for details and controls.

## Help

<details>
<summary><strong>I cannot see the release or download the APK.</strong></summary>

If the repository is private, sign in to the GitHub account that was invited to it and accept the invitation. Open [Releases](https://github.com/thenameisyash69/SONIC/releases), then expand **Assets**. A **Pre-release** label describes release maturity; repository visibility controls who can access it.

</details>

<details>
<summary><strong>Android blocks the Accessibility switch.</strong></summary>

On phones that provide this option, open **Phone Settings > Apps > SONIC > three-dot menu > Allow restricted settings**. Then return to Accessibility settings and enable SONIC. Menu names vary by device. Enable this access only for a copy you trust from this repository.

</details>

<details>
<summary><strong>Gemini will not connect, or a quota error appears.</strong></summary>

Check your internet connection, confirm **Cloud AI** is enabled, and verify that you pasted only the API key. Tap **TEST** in the AI connection section. Authentication errors, quota limits, timeouts, and Google service availability are different issues; follow the error shown. A saved key alone does not guarantee available quota or access to every model.

</details>

<details>
<summary><strong>SONIC can hear me, but screen actions do not work.</strong></summary>

Enable both Android Accessibility access for SONIC and SONIC's **Read the screen** switch. Keep the intended app visible and unlocked. Some screens, protected content, and third-party app layouts may not be accessible.

</details>

<details>
<summary><strong>Listening stops when I leave the app.</strong></summary>

Confirm **Continuous listening** is enabled and microphone access is allowed. Check your phone's battery and background-app settings for SONIC if the system keeps stopping it. Live mode also needs a working internet connection. Background behavior varies by Android version and manufacturer.

</details>

<details>
<summary><strong>Android says the package conflicts with an existing app.</strong></summary>

An earlier development build may use a different signing certificate. Android cannot update that installation with this release APK. Use another device for release testing if you need to preserve the existing installation. Uninstalling or clearing app data removes local settings and credentials.

Future updates signed with the same release key and an appropriate version can update the release installation normally.

</details>

<details>
<summary><strong>How do I report a problem?</strong></summary>

Open an [issue](https://github.com/thenameisyash69/SONIC/issues) and include your SONIC version, phone model, Android version, steps to reproduce, and the exact error. If another app is involved, include its name and version. Remove API keys, contact details, private messages, and other personal information from screenshots and logs.

</details>

## License

The current SONIC project uses the [Apache License 2.0](LICENSE). Included third-party components retain their own licenses and attribution requirements; see [Third-party notices](THIRD_PARTY_NOTICES.md).

This repository distributes the app and its documentation. Application source code is not published here.

---

<p align="center">
  <strong>SONIC</strong><br>
  Your voice. Your phone. Your language.<br><br>
  <a href="https://github.com/thenameisyash69">thenameisyash69</a> &nbsp; / &nbsp;
  <a href="https://github.com/thenameisyash69/SONIC/releases">Releases</a> &nbsp; / &nbsp;
  <a href="https://github.com/thenameisyash69/SONIC/issues">Feedback</a> &nbsp; / &nbsp;
  <a href="#top">Back to top</a>
</p>
