# IVR Call Assistant privacy policy

Effective 30 December 2026 · Version 2.7.0 · GxAbdullah

IVR Call Assistant helps a user communicate with an automated telephone system in the MRemind call window. It is independent of MRemind. Use it only for authorised work and with the permissions required for your calls.

## What the extension handles

- **Call details.** The values you enter may include member IDs, patient names and pronunciations, dates of birth and service, provider numbers and tax IDs. They may include personal, health and financial information. The extension processes them in the active page to prepare speech and optional keypad tones.
- **Call audio.** The extension checks the active WebRTC connection and audio tracks. Preview plays locally. Play sends the selected field through the connected call. Send tones transmits a keypad sequence. The extension can disable the microphone locally when you select that control.
- **Automatic captions.** Incoming audio is transcribed locally by default on every supported call. Pause before connecting if permission is missing. A fresh page load enables captions again. Hold to talk temporarily enables only the existing locally muted call microphone. Chrome may need to download its US English language pack. There is no cloud transcription fallback. Generic insurance phrase hints assist recognition where supported. You can correct finished lines in the panel.
- **Optional recording.** Record calls is off by default. After confirmation the setting persists locally for this Chrome profile until switched off. It applies to the current and future supported calls. Only enable with all necessary permissions. Incoming and outgoing audio, including speech played into the call, are mixed on the device. A server mute might not silence the local track. No extra microphone is opened. The extension saves WebM audio in its local IndexedDB until deleted or browser storage is cleared or removed. Use Saved recordings to listen, download or delete. These files can include sensitive information. Anyone using the same profile may access them. The extension does not encrypt them separately or upload them.

- **Offline speech.** The offscreen permission runs a bundled worker for Fenrir, Heart and Michael. The selected phrase goes to that worker on this device. The panel keeps prepared audio in memory for replay. Changing voice, clearing fields, closing the panel, detected hangup or the three-minute field timeout clears the preparation cache. Editing a phrase invalidates its cached audio. The worker terminates after one idle minute.

## Who receives information

The developer operates no collection server, analytics or advertising service. The extension does not sell data or transmit it to the developer. Speech and tones sent into a call reach the call provider and recipient. Preview audio could be heard through an open microphone. Use headphones.

The extension works in the MRemind page to reach the call connection. Treat data in the panel as accessible to that page and its scripts. The portal and call provider have their own handling and retention practices. A local caption does not prevent a provider from recording the underlying call.

## Retention and deletion

Clear fields, closing the panel, three idle minutes or detection of a closed or changed call clear form entries. Check and clear the form before changing patients. Call detection can miss changes in a reused connection.

The current transcript remains in the call window. The toolbar keeps a copy of the latest captioned call in Chrome extension session memory, including after a call window closes. Starting another captioned call replaces the toolbar copy. Clear captions removes the selected transcript and pauses active recognition. Close any remaining call windows and restart Chrome to clear session copies. The extension does not sync transcripts.

A transcript download creates a plain-text file in the location Chrome selects. Clearing captions does not erase recordings or downloaded files. Deleting a recording does not remove downloaded copies. Save them only to approved locations and delete them according to your organisation's policy.

## Limited use and contact

IVR Call Assistant uses information received from Google APIs only to provide the described call features, in accordance with the Chrome Web Store User Data Policy and its Limited Use requirements.

For general privacy enquiries use [project support](https://github.com/gxabdullah/ivr-call-assistant-showcase/issues). Issues are public. Never include call details, health information, identifiers, transcripts, credentials or screenshots containing private data.
