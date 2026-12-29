<img src="logo.png" alt="" width="68">

# IVR Call Assistant

A desktop Chrome extension for MRemind calls, developed by **GxAbdullah**.

When an automated phone system asks for an ID, preview it through your headphones. Check the letters and digits, then play just that field into the call.

[Watch the 20-second demo](demo.mp4) · [Privacy policy](PRIVACY.md) · [Support](https://github.com/gxabdullah/ivr-call-assistant-showcase/issues)

![Patient panel showing a fictional member ID, name and two dates](patient.png)

## Read provider numbers one digit at a time

Enter a 10-digit NPI or a 9-digit Tax ID. The preview displays the exact order, including repeated digits and leading zeros. The extension checks length and formatting. It does not verify ownership.

![Provider controls with fictional numbers](provider.png)

## Follow incoming prompts

With permission, enable US English captions in the Captions tab. Recognition runs on the device where Chrome supports it. Save the latest transcript as a text file before starting another call. Check important numbers against the original prompt.

![Incoming captions in a simulated call](captions.png)

## Install from the Chrome Web Store

**Version 2.4.0 is a preview. No Chrome Web Store listing is live yet.** This repository contains the product guide and demonstration only. GitHub's Download ZIP button downloads these showcase files.

Once the official listing is available, follow the store link that will be posted here, verify the publisher, select **Add to Chrome** and review the permissions. Pin the extension, reload MRemind and open the assistant in the call window. If you want captions, install the US English pack when prompted and choose **Enable captions** before your call.

## Before using it at work

- Use an approved test call and fictional details first. The demo uses simulated calls and sample data.
- Use one connected WebRTC call in the top-level portal window. A server-side mute may block all outgoing audio. The local **Mute mic here** control is available for background noise.
- Check your microphone after playback and clear fields before changing patients.
- Obtain permission before transcribing. Store downloaded transcripts only in approved locations. Never post real call details in GitHub issues.

Independent project. No affiliation with or endorsement by MRemind. [Usage terms](LICENSE.txt).
