# IVR Call Assistant privacy policy

Effective 1 January 2027 · Version 2.9.0 · GxAbdullah

IVR Call Assistant helps a user communicate with an automated telephone system in a compatible call window. It is independent of your phone provider. Use it only for authorised work and with the permissions required for your calls.

## Calling website

You grant optional HTTPS access to one host at a time. Chrome retains the chosen host locally for automatic startup. Pasted paths, queries and fragments are discarded. Scripting access loads the call controls on all top-level pages of that host. Only connect trusted websites. Close old tabs before changing or removing access. Switching sites disables automatic recording. Saved audio and notes remain available across sites in the same profile. Use separate Chrome profiles for separate organisations.

## Recordings and floating captions

New audio is encoded locally as MP3. Older WebM recordings remain available, with optional local conversion. A saved reason for a call is stored in this Chrome profile with the recording until deletion. Notes are not included in downloaded files. Do not put sensitive details in notes unless authorised. The floating caption window displays recent incoming speech and may be visible on a shared screen. Hiding the window does not pause recognition.

## Folder copies and contact

When recording starts, the extension looks for a visible dialled number in the call interface and stores it with the recording if identified. File names contain this number or Unknown and the local start date and time. The optional folder picker stores a directory handle in extension IndexedDB. With write permission the extension saves additional MP3 copies to IVR Call Assistant in the chosen location. Stop saving folder copies removes the stored handle. Delete exported files separately. A synced folder may send these files to your own cloud storage provider. Use an approved location only.

Selecting GxAbdullah opens WhatsApp via wa.me in a new tab without adding call data to the link. Do not send patient details in support messages.

## What the extension handles

- **Call details.** The values you enter may include member IDs, patient names and pronunciations, dates of birth and service, provider numbers and tax IDs. They may include personal, health and financial information. The extension processes them in the active page to prepare speech and optional keypad tones.
- **Call audio.** The extension checks the active WebRTC connection and audio tracks. Preview plays locally. Play sends the selected field through the connected call. Send tones transmits a keypad sequence. The extension can disable the microphone locally when you select that control.
- **Automatic captions.** Incoming audio is transcribed locally by default on every supported call. Pause before connecting if permission is missing. A fresh page load enables captions again. Hold to talk temporarily enables only the existing locally muted call microphone. Chrome may need to download its US English language pack. There is no cloud transcription fallback. Generic insurance phrase hints assist recognition where supported. You can correct finished lines in the panel.
- **Optional recording.** Record calls is off by default. After confirmation the setting persists locally for this Chrome profile until switched off or the website changes. It applies to the current and future supported calls. Only enable with all necessary permissions. Incoming and outgoing audio, including speech played into the call, are mixed on the device. A server mute might not silence the local track. No extra microphone is opened. The extension saves MP3 audio in its local IndexedDB until deleted or browser storage is cleared or removed. Use Saved recordings to listen, download or delete. These files can include sensitive information. Anyone using the same profile may access them. The extension does not encrypt them separately or upload them.

- **Offline speech.** The offscreen permission runs a bundled worker for Fenrir, Heart and Michael. Opening the panel preloads the model. Names and dates prepare automatically after edits. Fenrir dates use pre-rendered word clips without sending a phrase to the worker. The selected phrase goes to that worker on this device. The panel keeps prepared audio in memory for replay. Changing voice, clearing fields, closing the panel, detected hangup or the three-minute field timeout clears the preparation cache. Editing a phrase invalidates its cached audio. The worker terminates after three idle minutes.

## Who receives information

The developer operates no collection server, analytics or advertising service. The extension does not sell data or transmit it to the developer. Speech and tones sent into a call reach the call provider and recipient. Preview audio could be heard through an open microphone. Use headphones.

The extension works in the chosen calling page to reach the call connection. Treat data in the panel as accessible to that page and its scripts. The portal and call provider have their own handling and retention practices. A local caption does not prevent a provider from recording the underlying call.

## Retention and deletion

Clear fields, closing the panel, three idle minutes or detection of a closed or changed call clear form entries. Check and clear the form before changing patients. Call detection can miss changes in a reused connection.

The current transcript remains in the call window. The toolbar keeps a copy of the latest captioned call in Chrome extension session memory, including after a call window closes. Starting another captioned call replaces the toolbar copy. Clear captions removes the selected transcript and pauses active recognition. Close any remaining call windows and restart Chrome to clear session copies. The extension does not sync transcripts.

A transcript download creates a plain-text file in the location Chrome selects. Clearing captions does not erase recordings or downloaded files. Deleting a recording does not remove downloaded copies. Save them only to approved locations and delete them according to your organisation's policy.

## Limited use and contact

IVR Call Assistant uses information received from Google APIs only to provide the described call features, in accordance with the Chrome Web Store User Data Policy and its Limited Use requirements.

For general privacy enquiries use [project support](https://github.com/gxabdullah/ivr-call-assistant-showcase/issues). Issues are public. Never include call details, health information, identifiers, transcripts, credentials or screenshots containing private data.
