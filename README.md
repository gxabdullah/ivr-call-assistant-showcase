<img src="logo.png" alt="" width="68">

# IVR Call Assistant

**Version 2.7.1** · Desktop Chrome · Developed by **GxAbdullah**

Follow and answer automated phone prompts during an authorised MRemind call. Preview a field through headphones, check the pronunciation and select Play to send just that field.

[Watch a simulated call](demo.mp4) · [Listen to Fenrir](IVR-Fenrir-Sample.mp3) · [Privacy policy](PRIVACY.md) · [Support](https://github.com/gxabdullah/ivr-call-assistant-showcase/issues)

## Prepare your response

Fenrir is the default US male voice. Michael and Heart are also available. The extension runs speech synthesis on the device. Preview names and dates before the prompt so the audio is ready when you need it. Use **Mute mic here** and **Hold to talk** to answer in your own voice.

![Patient panel with a fictional member ID, name and dates](patient.png)

## Check each digit

The provider panel reads a 10-digit NPI or 9-digit Tax ID one digit at a time, preserving leading zeros and repeats. The extension checks formatting. Verify the number and the recipient before sending.

![Provider controls with fictional numbers](provider.png)

## Follow the call

Incoming captions start automatically on supported calls. **Get permission before connecting, or pause captions first.** A fresh page enables them again. Chrome may ask to install a local US English pack. Select a finished line to correct it, then download the transcript before the next call. Check important details against the original audio.

![Editable incoming captions in a simulated call](captions.png)

## Optional recording

**Record calls is off by default.** Enabling it in the toolbar popup records both sides of the current and future supported calls until you switch it off. Only enable it with permission from everyone involved. Check the recording status in the call window. A server-side mute may leave local audio audible in a recording.

Use **Saved recordings** to listen, download WebM audio or delete it. Audio stays in the Chrome profile until deleted or browser data is cleared. Anyone with access to that profile may be able to listen. Delete downloads separately. Never include real call information in a support issue.

The solid red dot means recording is active. A hollow ring means waiting. Hover for details. An amber dot indicates an interruption. To save additional WebM files, open the toolbar, choose Set recording folder, and select Documents. If Chrome restricts that folder, create and select IVR Call Assistant inside Documents. Keep write access enabled. Files use the dialled number when identifiable, otherwise Unknown, followed by local date and time. Check Saved recordings for failed copies. Delete external copies separately. Dismiss the transcript prompt with × without deleting captions. Opening the panel preloads the voice model and valid names and dates prepare locally as you type.

## Chrome Web Store

The store listing is pending publication. This showcase contains demonstration materials only. When the official listing is available, use its **Add to Chrome** button, review the permissions and reload MRemind. Use an authorised account, a single call in the top-level window and fictional test data before using the extension at work.

Independent project. No affiliation with or endorsement by MRemind. [Usage terms](LICENSE.txt).
