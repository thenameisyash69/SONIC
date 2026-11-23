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
  <a href="#help">Help</a> &nbsp; / &nbsp;
  <a href="#known-flaws-and-limitations">Flaws</a>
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
      Dictate WhatsApp messages and text in Roman letters while keeping the language you spoke.
    </td>
  </tr>
</table>

| Also inside | What you can do |
| :--- | :--- |
| Apps and contacts | Open installed apps, look up saved contacts, and request calls. Uncertain contact matches ask you to choose. |
| WhatsApp messages | Prepare a message for a named recipient and confirm sending. The optional Direct message setting changes this behavior; see below. |
| Dictation and clipboard | Type into supported visible text fields or copy requested text to the clipboard. |
| Requested screen control | Read, tap, type, scroll, swipe, go back, and go home with the required screen access enabled. |
| Deep Analyze | Combine accessible screen content with local OCR to read text or locate a requested control. Screenshot-based OCR requires Android 11+. |
| Music and video | Request Spotify music, search or play supported YouTube results, and pause, resume, or change tracks through available controls. |
| YouTube screen actions | Request supported like, dislike, subscribe, and visible ad-skip/close actions. Availability depends on the current screen. |
| Phone controls | Adjust media volume and brightness, control the flashlight, check battery information, and request Wi-Fi or Bluetooth changes. |
| Camera and gallery | Open the camera or gallery, take a photo with SONIC's visible countdown, and request video recording controls in supported camera apps. |
| Alarms, timers, and maps | Hand alarm/timer requests to a compatible clock app and destinations or nearby searches to a maps app. |
| Lock and screenshots | Request a screen lock or screenshot on Android 9+. Saving a screenshot directly through SONIC requires Android 11+; other supported versions use Android's screenshot action. |
| Assistant shortcuts | Select SONIC as the digital assistant on supported phones and use the SONIC Controls Quick Settings tile to disable screen control. |

Feature availability depends on your Android version, device, permissions, installed apps, and their current layouts. Some actions open another app for you to finish. **SMS sending is disabled in the current build; SONIC's messaging flow supports WhatsApp.**

## What's improved in 2.0

- **Listening controls:** The glowing circle switches listening ON or OFF. While listening is ON, "Wake up Sonic" brings the dashboard forward.
- **Live replies:** Gemini speaks the results of supported phone actions in Live mode. Replies use the phone's media audio output and volume.
- **Reply playback:** A corrected audio-queue race addresses replies that could lose audio or remain waiting after playback.
- **App matching:** Improved matching uses the apps actually installed on your phone, including supported commands across languages.
- **Contact matching:** Contact requests use your current address book. Supported exact matches across scripts take priority; duplicate or uncertain matches still require a choice.
- **Screen-service status:** SONIC distinguishes accessibility permission being enabled from the service actually being connected and provides recovery guidance.

These improvements do not establish equal reliability on every phone, app, or language.

## Download

**Build covered: SONIC 2.0** &nbsp; | &nbsp; **Android 8.0+** &nbsp; | &nbsp; **APK: 59.35 MB / 56.60 MiB**

Open [Releases](https://github.com/thenameisyash69/SONIC/releases), select the **2.0** release when available, expand **Assets**, and download **`SONIC-2.0-release.apk`** on your phone.

This README describes the prepared 2.0 build. If the release or file is absent, it has not yet been made available there; a locally prepared APK is not proof of publication.

| Release asset | What it contains | Needed to install? |
| :--- | :--- | :---: |
| **`SONIC-2.0-release.apk`** | The signed Android app. | **Yes** |
| `SHA256SUMS.txt` | The checksum for that APK. | Optional |
| Source code (zip) | GitHub's automatic archive of the download repository's committed files. | No |
| Source code (tar.gz) | The same repository archive in another format. | No |

The download repository is intended for the app and its documentation. GitHub's automatic archives contain the files committed to that repository; they do not extract source code from the APK. If the repository is private, downloaders need a GitHub account with access.

<details>
<summary><strong>Verify the version 2.0 APK</strong></summary>

The packaged `SONIC-2.0-release.apk` is **59,349,126 bytes**. Its SHA-256 checksum is:

```text
fc0965760844dc864b6bdaef37251a45ce773e8ef6bf1eed528c45513f1c5ba8
```

On Windows, open PowerShell in the download folder and run:

```powershell
Get-FileHash -LiteralPath .\SONIC-2.0-release.apk -Algorithm SHA256
```

Compare the result with the checksum above and the release's `SHA256SUMS.txt`. Letter case does not matter. This checksum identifies this exact APK; a rebuilt APK may have a different checksum even if its displayed version is unchanged.

</details>

## Quick start

1. **Install the APK.** Open the downloaded file on an Android 8.0 or newer phone. If Android asks, enable **Allow from this source** for the browser or file manager opening the file, then return and tap **Install**.

2. **Review permissions.** Open SONIC and tap **ALLOW ALL PERMISSIONS** to start the permission prompts. Review each Android prompt; this button does not grant special access automatically. Microphone access enables voice, contacts and phone access support calls, and notifications show listening status. Tap **START TALKING**, or **CARRY ON ANYWAY** if you skipped a permission.

3. **Open SONIC settings.** Tap the **ONLINE / OFFLINE** button at the top right of the main screen.

4. **Create your Gemini API key for cloud features.** Open [Google AI Studio](https://aistudio.google.com/apikey), sign in, and create an API key. Select or create a project if asked. Copy your own key.

5. **Connect cloud AI.** Under **2. AI CONNECTION**, enable **Cloud AI**, paste your key, and tap **SAVE & CONNECT**. Wait for the connection result. SONIC chooses compatible models automatically; Live audio is checked when listening starts. **TEST** checks the saved connection, and **REMOVE** deletes the saved key, disables Cloud AI, and stops Live streaming.

6. **Enable screen actions if you want them.** Under **3. PERMISSIONS & SHORTCUTS**, tap **MANAGE** beside **Screen control** and enable SONIC in Android Accessibility settings. Return to SONIC and enable **Read the screen** under **1. CONVERSATION**. Reading or interacting with other app screens needs both settings and a connected service. Enable **Notification access** for supported media-session control.

7. **Start a conversation.** Select **Live** under **Conversation mode**, tap **BACK**, and tap the large glowing circle. Enable **Continuous listening** if you want listening to continue across apps. While Live listening is active, ordinary commands do not need a wake phrase. **"Wake up Sonic"** requests the dashboard; it cannot start the microphone when listening is OFF.

8. **Stop when finished.** Tap the circle again or use **Stop** in SONIC's listening notification. Starting another session requires an explicit start. Keep **Direct message** off if you want WhatsApp to wait for a separate send confirmation.

**Recommended starting order: English, then Hindi / Hinglish, then your other configured languages.** This is a setup recommendation, not a fixed language restriction.

Cloud AI and Live voice need internet access and an API key with available Gemini quota. Google's usage limits and any applicable charges apply.

| Conversation mode | How it works |
| :--- | :--- |
| **Live** | Streams microphone audio to Gemini and plays Gemini's spoken replies. Requires cloud setup, internet, and Live model access. |
| **Offline** | Uses Android speech recognition for supported commands and local phone actions. Fully offline speech depends on the installed recognizer and language packs. |
| **Android Continuous** | Uses Android recognition for continuous local listening. Background recognition requests offline speech; a compatible engine and offline language pack may be required. |

To use supported local actions without Gemini, turn off **Cloud AI** and choose a local conversation mode. Local command processing does not require a Gemini API call, but Android speech services and the apps you open can still need the internet. Supported commands can differ between conversation modes. **Offline mode has no general-purpose on-device chatbot.** Live connection loss is not a promise of automatic offline continuation; select a local mode when needed.

**Try a first command:**

| Say | Purpose |
| :--- | :--- |
| "Open YouTube" | Open an installed app. |
| "What is my battery percentage?" | Check the battery. |
| "What is 24 times 7?" | Calculate an answer. |
| "Turn on the flashlight" | Use the phone's flashlight if available. |
| "Set volume to 50 percent" | Adjust media volume. |
| "Set brightness to 50 percent" | Adjust brightness with Modify system settings enabled. |
| "Turn on Bluetooth" | Request a change through the phone's Settings screen. |
| "Read the screen" | Read accessible text with screen control enabled. |
| "Type kya kar rahe ho" | Dictate into a supported visible text field. |
| "WhatsApp Rahul saying I will be there in ten minutes" | Prepare a message to a matching saved contact. |
| "Play Varman Theme on Spotify" | Request music in Spotify. |
| "Set a timer for five minutes" | Hand a timer request to a compatible clock app. |

Names such as Rahul are examples; use a person saved in your own contacts. Confirm the intended recipient and text before sending.

**Conversation preference:** The **Call me Boss** switch enables the optional spoken honorific. You can turn it off in settings.

## WhatsApp: draft, check, send

By default, SONIC prepares the message and waits for **"send it"**. Sending through SONIC requires **Read the screen** and a connected accessibility service so it can check the visible chat and message.

| Setting or request | Expected behavior |
| :--- | :--- |
| **Direct message OFF** | Prepare the WhatsApp message and wait for a separate send confirmation. This is the default. |
| **Direct message ON** | A send request can proceed without the extra "send it" step, after visible-recipient and message checks. |
| An explicit draft request | Prepare the draft without immediately sending it, including when Direct message is on. |
| Multiple requested recipients | Process supported named recipients in sequence. A partial result can mean only some recipients were processed. |

If the chat or message changes, the target is ambiguous, or the app does not expose usable controls, SONIC may stop or report a partial result. A verified send action or visible submission **does not prove delivery or that the recipient read the message**.

## Your language, in Roman letters

**Speak in your language. Keep its words. Write them with English letters.**

| Speaking preference for getting started | Language |
| :---: | :--- |
| **1 - First preference** | **English** |
| **2 - Next preference** | **Hindi / Hinglish** |
| **3 - Other options** | Other configured languages, including Marathi, Gujarati, Tamil, and more. |

Recognition quality depends on the phone, speech provider, language, and surrounding noise. A configured language profile does not guarantee that the phone has a suitable recognizer or voice.

SONIC converts supported native-script message and typing payloads into Roman letters. For example:

| Spoken language | Message or typed text |
| :--- | :--- |
| Hindi / Hinglish | `kya kar rahe ho` |
| Marathi | `kay zhala` |
| English | `what are you doing?` |

The Hindi example stays Hindi in Roman letters rather than becoming an English translation. Existing English text stays unchanged. Contact names, recipient identities, and app targets are handled separately from the outgoing message body. Roman-letter writing does not force spoken replies into English.

Roman spelling can vary, and recognition or model-generated wording can contain mistakes. Review the draft. If a script cannot be fully converted, provide the intended Roman spelling instead.

<details>
<summary><strong>See the 24 configured language profiles</strong></summary>

English, Hindi, Marathi, Urdu, Gujarati, Bengali, Tamil, Telugu, Punjabi, Marwari, Kannada, Malayalam, Kashmiri, Assamese, Odia, Nepali, Konkani, Sindhi, Maithili, Dogri, Sanskrit, Manipuri, Bodo, and Santali.

These are configured profiles, not a guarantee of equal speech recognition, command coverage, pronunciation, or Roman spelling across all 24 languages.

</details>

## Permissions

Enable the access needed for the features you use. You can change Android permissions and special access later in your phone's settings.

| Access | What it enables |
| :--- | :--- |
| Microphone | Voice commands and conversations. |
| Contacts | Finding saved contacts by name for calls and WhatsApp messages. |
| Phone / Calls | Placing a requested call. |
| Camera | Requested camera/photo/video features. |
| Storage on Android 8-9 | Saving requested photos to the public gallery. This legacy permission is limited to those versions. |
| Notifications | Showing SONIC's listening notification with its Stop control. |
| Accessibility + Read the screen | Requested screen reading, taps, typing, navigation, and supported WhatsApp or media screen actions. |
| Accessibility for lock/screenshots | Requested screen lock and screenshot actions on supported Android versions. |
| Notification access | Reading available active media sessions for playback control and what is playing. This is separate from permission to show notifications. |
| Display over other apps | Showing SONIC's listening glow over another app. |
| Modify system settings | Changing screen brightness. |
| Nearby devices / Bluetooth access | Reading Bluetooth state on supported Android versions. Settings-screen control still depends on accessible controls. |
| Battery optimization exemption | Allowing background listening where Android permits it. It does not override force-stop or every manufacturer restriction. |

Internet/network access, audio adjustment, and alarm handoffs also use Android-declared permissions that do not present ordinary runtime prompts. SONIC does not request location access for maps; the maps app handles its own location permission.

**Optional shortcuts:** Tap **SET ASSISTANT** in SONIC settings to select it as your digital assistant. Use **Power-button shortcut > SET UP** if supported; button behavior varies by manufacturer. Assistant entry while listening is OFF can open SONIC without turning the microphone on.

The **SONIC Controls** Quick Settings tile disables connected accessibility screen control. To enable it again, the tile opens Android Accessibility settings; you must enable SONIC there yourself. It is not the listening ON/OFF switch.

## Privacy

Your choices determine which features can access the microphone, screen, and cloud services.

- **Your own API key.** SONIC has no shared developer key. Saved credentials are encrypted with an Android Keystore AES-GCM key; hardware backing depends on the device. The credential is decrypted in memory and sent to Google for API authentication.
- **Live audio goes to Gemini while listening.** This includes time spent before a wake phrase. Stop listening to end microphone streaming. SONIC processes microphone audio in memory rather than saving audio recordings.
- **Cloud requests can contain task context.** Requests, relevant conversation context, action results, and relevant message or contact details may be sent to Gemini. A locally executed action in Live mode can still have its request and result processed by Gemini. SONIC does not upload the entire address book.
- **Screen analysis uses local tools.** In this build, Deep Analyze combines accessibility data with on-device screenshot OCR; it does not itself upload the screenshot to Gemini. Screen text or action results relevant to a cloud conversation may still be sent to Gemini.
- **Local speech and SDKs have their own policies.** Android recognition and text-to-speech behavior depends on the installed services. SONIC has no app-owned analytics or central account tracking. Bundled ML Kit OCR runs on the device, but its SDK may collect diagnostic and usage information under [Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure). Google's Gemini API terms and data policies apply to cloud use.
- **Your phone keeps settings and captures.** Settings and encrypted credentials are stored in app-private data; conversation/action history is held in memory for the current process. Requested photos, videos, and saved screenshots are separate gallery files.
- **Keep your key available for a new installation.** App data is excluded from Android cloud backup and device transfer. Uninstalling SONIC or clearing its data removes saved settings and credentials. It does not erase gallery captures or data already handed to Google or another service.

Disable **Cloud AI**, disable **Read the screen**, use **REMOVE** to delete the saved key, or revoke the relevant Android access to withdraw those features. Removing the API key also disables Cloud AI and stops Live streaming. Disabling screen control does not by itself end Live microphone streaming; use the listening Stop control.

Read the [full privacy policy](PRIVACY.md) for details and controls.

## Help

<details>
<summary><strong>I cannot see the release or download the APK.</strong></summary>

If the repository is private, sign in to the GitHub account that was invited and accept the invitation. Open [Releases](https://github.com/thenameisyash69/SONIC/releases), select the intended version, and expand **Assets**. If 2.0 is not listed, it is not available there yet. A **Pre-release** label describes release maturity; repository visibility controls access.

</details>

<details>
<summary><strong>Android blocks the Accessibility switch.</strong></summary>

On phones that provide this option, open **Phone Settings > Apps > SONIC > three-dot menu > Allow restricted settings**. Then return to Accessibility settings and enable SONIC. Menu names vary by device. Enable this access only for a copy you trust.

</details>

<details>
<summary><strong>Accessibility says "Not working. Tap for info".</strong></summary>

An enabled permission does not mean the service is connected. Open SONIC's Android Accessibility entry, switch it off and then on, and return to SONIC. If this recurs, check the phone's battery/background-app settings and collect its model, Android version, and service/crash details.

SONIC can detect disconnection and provide guidance. It cannot silently reverse Android force-stop or override manufacturer process restrictions. The same status on two phones does not prove the same cause.

</details>

<details>
<summary><strong>Gemini will not connect, or a quota error appears.</strong></summary>

Check the internet connection, confirm **Cloud AI** is enabled, and verify that you pasted only the API key. Tap **TEST** in the AI connection section. Authentication errors, quota limits, timeouts, and Google service availability are different issues; follow the error shown. A saved key or successful regular connection test does not guarantee available Live quota or access to every model.

</details>

<details>
<summary><strong>SONIC hears me, but screen actions do not work.</strong></summary>

Enable Android Accessibility for SONIC and SONIC's **Read the screen** switch, then confirm the service is connected. Keep the intended app visible and unlocked. App locks, protected content, custom controls, or changed third-party layouts may prevent the action. Deep Analyze's screenshot/OCR path needs Android 11+ and can be blocked by secure screens.

</details>

<details>
<summary><strong>Listening stops when I leave the app, or the wake phrase does nothing.</strong></summary>

Confirm listening is ON, **Continuous listening** is enabled, and microphone access is allowed. Live mode needs internet and Gemini access; local continuous recognition may need an offline language pack. Review battery/background-app restrictions if Android keeps stopping SONIC.

"Wake up Sonic" works within an already listening session. When listening is OFF, start it with the glowing circle. SONIC's continuous voice service is not started automatically at boot.

</details>

<details>
<summary><strong>SONIC's voice is silent or too quiet.</strong></summary>

Check **media volume**, rather than only ringtone volume, and the selected audio output. Live replies follow the phone's media route, including a connected headset. Local replies also depend on an available Android text-to-speech engine and language voice.

</details>

<details>
<summary><strong>A WhatsApp message stays as a draft, or an SMS request is rejected.</strong></summary>

With **Direct message** off, a WhatsApp draft waits for "send it". Sending also requires a connected accessibility service, Read the screen, and an unchanged visible recipient and message. If SONIC cannot verify submission, check the chat before asking again.

SMS sending is intentionally disabled in this build. Its presence in older descriptions or internal action names does not make it an available feature.

</details>

<details>
<summary><strong>Android says the package conflicts with an existing app.</strong></summary>

An earlier development build may use a different signing certificate. Android cannot update that installation with the release APK. Use a separate device if you need to preserve the existing installation; uninstalling or clearing app data removes local settings and credentials.

The prepared 1.0 and 2.0 production APKs use the same release certificate. Correctly versioned updates with that certificate can normally preserve app data. A matching name alone does not prove a matching signature.

</details>

<details>
<summary><strong>How do I report a problem?</strong></summary>

Open an [issue](https://github.com/thenameisyash69/SONIC/issues) and include your SONIC version, phone model, Android version, conversation mode, steps to reproduce, and exact error. If another app is involved, include its name and version. Describe whether the command was spoken or typed.

Remove API keys, contact details, private messages, and other personal information from screenshots and logs.

</details>

## License

The current SONIC project uses the [Apache License 2.0](LICENSE). Included third-party components retain their own licenses and attribution requirements; see [Third-party notices](THIRD_PARTY_NOTICES.md).

SONIC can be distributed as a signed APK with accompanying documentation. Application source code is not included in this documentation bundle. R8 optimization and obfuscation make APK code harder to read, but do not prevent inspection or decompilation.

## Known flaws and limitations

These are current capability limits and remaining validation gaps. They should be considered before relying on SONIC for a task.

| Area | Current limitation |
| :--- | :--- |
| Offline intelligence | No general-purpose on-device language model is bundled. Local commands cover supported actions; open-ended AI answers need Gemini. "Offline" does not guarantee every Android speech service or target app works without a network. |
| SMS and future features | SMS sending is disabled. Dedicated reminders, calendar event management, and scheduled routines are not implemented as executable SONIC skills. Opening Calendar is an app-launch action. |
| Wake and background listening | The wake phrase cannot turn on an OFF microphone. Long listening sessions use battery, and Live sessions use data/API quota. Android or manufacturer restrictions can stop the service. |
| Accessibility reliability | Android can leave the accessibility grant enabled while the service is disconnected. Recovery may need manual intervention; SONIC cannot override force-stop, protected screens, or app locks. |
| Third-party app control | WhatsApp, Spotify, YouTube, browser, camera, and Settings workflows depend on current layouts and exposed controls. An update, ambiguous target, or inaccessible screen can produce a blocked or partial result. |
| Messaging | Misrecognition can change a name or message. Direct message can send without a second spoken confirmation. Check recipient/text carefully; visible submission does not establish delivery. |
| Media and ads | Playback depends on the app, account, region, subscriptions, and available sessions. SONIC cannot bypass paywalls or unskippable ads; it can only use supported controls exposed by the app. |
| Languages and Roman text | All 24 profiles do not have equal recognition, command, voice, or transliteration coverage. Roman spelling can vary; unsupported conversion may require you to supply the spelling. |
| Android version and hardware | Android 8.0 is the installation minimum, not a guarantee of every feature. Lock/system screenshots need Android 9+; screenshot OCR/direct screenshot saving need Android 11+. Camera/flash/telephony actions need suitable hardware. |
| Alarms, timers, camera, and maps | A handoff does not prove that a timer started, an alarm saved, a video file saved, or the intended destination was selected. Review the receiving app and any partial-result explanation. |
| AI answers and response time | Gemini can misunderstand requests or give incorrect answers. Network conditions, quotas, model availability, recognition, and app loading affect response time; there is no zero-latency or measured "90% offline" guarantee. |
| Outdated descriptions | Some older docs, onboarding text, and internal skill descriptions still mention SMS or Gemini screenshot analysis. The current implementation disables SMS sending and performs Deep Analyze locally. |
| Security and release readiness | Keystore hardware backing varies by device. Passing static scans or dependency checks is not proof of complete security, and licensing review remains incomplete. |

**Validation has limits.** Existing physical-phone evidence mainly covers an OPPO CPH2637 on Android 16/API 36. Some Live checks used typed commands and a development-certificate R8 copy, so they do not establish full acoustic reliability or universal compatibility for the production-signed download. Broader device, long-duration/background, and acoustic testing remains necessary.

The 15-16 November release audit recorded **1,284 passing JVM tests, zero release-lint errors, and 60 lint warnings**. These are recorded results, not a fresh test run or a guarantee of every feature. [Release checks](SECURITY_CHECKS.md) describes the point-in-time security/build checks and remaining license-review limits.

---

<p align="center">
  <strong>SONIC</strong><br>
  Your voice. Your phone. Your language.<br><br>
  <a href="https://github.com/thenameisyash69">thenameisyash69</a> &nbsp; / &nbsp;
  <a href="https://github.com/thenameisyash69/SONIC/releases">Releases</a> &nbsp; / &nbsp;
  <a href="https://github.com/thenameisyash69/SONIC/issues">Feedback</a> &nbsp; / &nbsp;
  <a href="#top">Back to top</a>
</p>
