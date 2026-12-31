<img src="logo.png" alt="" width="68">

# IVR Call Assistant

**Version 2.9.0** · Desktop Chrome · Developed by **GxAbdullah**

Preview and send one spoken response at a time during an automated phone call. Follow incoming captions, correct the transcript and save an optional MP3 recording with a short note.

[Listen to Fenrir](IVR-Fenrir-Sample.mp3) · [Privacy policy](PRIVACY.md) · [Support](https://github.com/gxabdullah/ivr-call-assistant-showcase/issues)

## Connect your calling website

1. Open setup after installation or select **Set up calling website** in the extension toolbar.
2. Paste the HTTPS address of the page where you make calls. Select **Connect website** and approve Chrome’s access request.
3. Reload the calling page and test with fictional details before using it at work.

Choose a trusted site. Access covers all pages on the selected host. The extension discards the path, query and fragment. Use one site per Chrome profile. End the call and close old tabs before choosing **Manage calling website** to switch or remove it.

The phone must use a compatible WebRTC connection in the main browser window. Embedded diallers and native desktop phones may be unsupported. Use one call at a time.

## Answer a prompt

Fenrir is the default US male voice. Michael and Heart are also available. Preview names and dates through headphones. Select **Play** to send the selected field to the call.

The green microphone with sound waves means your mic is live. Select it to mute. The red slashed microphone means muted. Use **Hold to talk** to speak briefly. The microphone icon disappears between calls.

The provider panel reads a 10-digit NPI or 9-digit Tax ID one digit at a time, preserving leading zeros and repeats. The extension checks formatting. Verify the number and the recipient before sending.

## Follow the call

Incoming captions start automatically on supported calls. **Get permission before connecting or pause captions first.** Chrome may ask to install a local US English pack. Drag the floating window to move it. Expanded captions follow the latest lines. Hiding the window keeps transcription running.

Correct finished lines in **Captions** and download the text before your next call. Check important details against the original audio.

## Recordings

**Recording starts off.** With permission from everyone involved, enable **Record calls** in the Recordings tab. It records both sides of supported calls until disabled or the website changes. A solid red dot means recording is active. A hollow ring means waiting. A server-side mute may leave local audio audible in a recording.

Open **Saved recordings** in the panel to listen, add a reason for the call, download MP3 audio or delete a recording. The toolbar also lets you select a folder for extra copies. File names include the dialled number when available, the date and the time.

Switching sites leaves saved calls and notes in the same Chrome profile. Use separate profiles for different organisations. Delete exported copies separately. Never post private call details in public issues.

## Demo and screenshots

[Watch the 31-second v2.9.0 demo](demo.mp4) · [Download the MP4](https://github.com/gxabdullah/ivr-call-assistant-showcase/raw/refs/heads/main/demo.mp4)

The walkthrough uses a simulated call and fictional details. Select a screenshot to see it at full size.

### Website setup

[<img src="setup.png" alt="Connect your HTTPS calling website in version 2.9.0" width="470">](setup.png)

### Patient and provider details

[<img src="patient.png" alt="Patient fields with the green live microphone" width="320">](patient.png)
[<img src="provider.png" alt="Provider ID and tax ID digit previews" width="320">](provider.png)

### Microphone and recordings

[<img src="muted.png" alt="Red slashed microphone with the Hold to talk control" width="320">](muted.png)
[<img src="recordings.png" alt="Saved call with a note and MP3 download controls" width="320">](recordings.png)

### Live captions

[<img src="floating.png" alt="Expanded floating caption window" width="550">](floating.png)

[<img src="captions.png" alt="Transcript with editable lines and download button" width="360">](captions.png)

## Chrome Web Store

The extension is not yet published. This public showcase contains documentation and demo media. The source and installation packages remain private.

Independent project. [Usage terms](LICENSE.txt)
