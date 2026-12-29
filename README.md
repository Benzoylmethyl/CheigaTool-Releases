[![CheigaTool. Free photo, video and PDF tools for Windows x64. Get the latest release.](assets/cheigatool.png)](https://github.com/Benzoylmethyl/CheigaTool-Releases/releases/latest)

<p align="center">
  <a href="https://github.com/Benzoylmethyl/CheigaTool-Releases/releases/latest"><strong>Download for Windows x64</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/Benzoylmethyl/CheigaTool-Releases/releases">Release notes</a>
  &nbsp; · &nbsp; <a href="SECURITY.md#check-a-download">Verify your installer</a>
</p>

**CheigaTool is a free Windows app for the small jobs that usually send you looking for another website.** Crop a screenshot, get a recording under an upload limit, merge a stack of PDFs or turn a voice memo into text. You can do all four in the same window. Your everyday edits run on your PC, with no account or subscription.

**First install?** On the [latest release](https://github.com/Benzoylmethyl/CheigaTool-Releases/releases/latest), choose the Windows file ending in **`-setup.exe`**. Already installed? Open **Updates** in the sidebar.

[Try a task](#what-do-you-want-to-do) · [Find a shortcut](#use-the-keyboard) · [Install and update](#install-and-update) · [Privacy and AI](#privacy-and-ai) · [Get help](#help)

**Try Quick Bar** · Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Space</kbd> while CheigaTool is running. Choose **Screenshot**, drag around part of the screen, draw an arrow and press <kbd>Ctrl</kbd> + <kbd>C</kbd>. Paste the result straight into a message or document.

## What do you want to do?

Choose a task to see how it works. If you already have a file, right-click it in File Explorer and choose **Open with CheigaTool**. On Windows 11, check **Show more options**.

<details open>
<summary><strong>Cut a video down to the bit I want</strong></summary>

![Drag the start to 4 seconds and the end to 16 seconds to keep a 12-second clip.](assets/trim.svg)

1. Drop your recording on **Home** and choose **Trim video**.
2. Drag the two ends of the selection and preview what’s inside. For a 20-second video, set the start at 4 seconds and the end at 16 to keep the middle 12.
3. Export the clip as a new file. Open **Export centre** to save the result or find the saved copy.

**Editing a recording?** Import timed subtitles or send a transcript from AI tools. Select the spoken lines you want to cut, review the selection and choose **Play edit** to check the mix. Use a Cut transition for transcript edits. Word highlighting estimates timing within each line.

The timeline supports clips, overlays, text and audio. Use keyframes for pan, zoom, opacity and saturation. **Smart reframe** follows movement when turning landscape video into a vertical clip. Check the crop when several things are moving.

</details>

<details>
<summary><strong>Crop a screenshot or turn a WebP into a PNG</strong></summary>

![A wide sunset screenshot with a square crop selected, followed by the saved PNG.](assets/crop.svg)

1. Copy an image. With CheigaTool running, press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> from any app.
2. Choose **Crop** to reframe it, **Resize** for exact dimensions or **Convert** to keep the picture and change the file type.
3. Choose PNG for a transparent image. For a photograph, try JPEG and adjust the quality to reduce its size.

**Photo** also has editable layers, colour replacement, curves, masks and retouching. For an animated GIF, open **GIF & animation** to save a single frame or change the timing.

</details>

<details>
<summary><strong>Merge PDFs, rearrange pages or hide sensitive text</strong></summary>

![A report and a separate signature page combined into a three-page PDF.](assets/merge.svg)

1. Open the PDFs together. Drag the pages into reading order, rotate any sideways scans and remove pages you don’t need.
2. Add annotations or fill supported form fields. Use **Redact** for private details. A rectangle drawn over text can leave the underlying text intact.
3. Export the finished PDF and reopen it to check each page. Keep the editable project private because it can still contain the original pages.

For a phone photo, use **Scan a document to PDF** to set the corners, straighten the page and reduce shadows. **Detect PDF form fields** suggests lines, boxes and checkboxes on a page. Review their placement before saving a fillable copy.

**Need to edit or compare a document?** Use **PDF to editable Word** to reconstruct text, tables and images. Check the layout and run OCR first for scanned text. **Compare two PDFs** highlights changes and can save an offline report. **Create a PDF/A archive copy** flattens the pages to images. Keep your editable original.

</details>

<details>
<summary><strong>Make a file small enough to send</strong></summary>

Open the photo, video or audio file. Pick the Discord or email preset, or enter the actual size limit shown by the service you’re using. The presets start at 10 MB and 20 MB respectively. Check the final size and quality before sending.

**Sending a folder of photos?** Open **Batch**, choose the images and set a recipe for their dimensions, format and filenames. Save the recipe if you’ll need it again.

In **Workflows**, combine up to 12 edits and save up to four output variants. Optionally select separate input and output folders for new images. Watching lasts for the session and stops in private mode. In **Export centre**, drag a saved local copy into another app.

</details>

<details>
<summary><strong>Erase an object from a photo</strong></summary>

1. Open **AI tools → AI object eraser** and choose your photo.
2. For the one-time setup, use **Open model page**. If you have permission to use the [LaMa model](https://huggingface.co/g-ronimo/lama/blob/7be723c92809c3b52f1bc11c1c403081b5243656/lama_512_int8.onnx), download `lama_512_int8.onnx` (62.1 MB) and select it in **Choose model**. CheigaTool verifies the file and uses it locally.
3. Brush over the object and its shadow. Compare the repair against the original before applying. Try a smaller selection if the background changes too much.

For a small blemish, **Photo → Retouch → Heal** works without a model.

</details>

<details>
<summary><strong>Record my screen with a webcam and cursor effects</strong></summary>

Choose screen recording and select the content to share. Enable the webcam if you want a camera overlay, then adjust its size and position. For click zoom and cursor highlighting, share an entire display and select the matching monitor if asked. Check what’s visible before recording.

</details>

<details>
<summary><strong>Transcribe a recording, add subtitles or remove a background</strong></summary>

| In AI tools | What you get |
| --- | --- |
| Audio transcription | Editable text from an interview, voice memo or meeting. |
| Automatic subtitles | Timed captions you can review against the recording. |
| Remove background | A cutout you can save as a transparent PNG. |
| Upscale | A larger image at 2× or 4× its original dimensions. |
| YouTube transcript | An available caption track as text, SRT or VTT, without downloading the video. |

Select the tool, download its model if prompted and choose your file. Review names and numbers before sharing a transcript. [How local AI works](#privacy-and-ai)

</details>

<details>
<summary><strong>Save a video, picture, thumbnail or audio from a link</strong></summary>

Copy a supported public link and press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd>. Or open **Download** and paste the link there. Look for the platform logo and ticks beside each available format.

- **YouTube** can offer MP4 up to 4K, MP3, thumbnails and transcripts.
- **Instagram, TikTok and Facebook** offer different options for photos, posts and short videos.
- **SoundCloud** links can offer audio when the track is available.

You can also save available YouTube captions as SRT or VTT. You can opt in to remembering waiting links and a preferred folder. Waiting links require a manual start.

The site, post type and original quality determine what you can save. Only download material you have permission to use.

</details>

<details>
<summary><strong>Clean up copied text, a spreadsheet or JSON</strong></summary>

Paste on **Home**. Choose **Clean up** for text, **Edit table** for rows of data or **Format JSON** for a structured response. From a table you can work with columns and make a chart. To find a different tool, press <kbd>Ctrl</kbd> + <kbd>K</kbd> and type what you want to do, such as `remove sound` or `combine my PDFs`.

</details>

<details>
<summary><strong>Save my edits and pick up where I left off</strong></summary>

**Save a project** when you want to change layers, PDF pages, frames or timeline edits later. A `.cheiga` file stores the work from one tab. Double-click it to reopen it in a fresh tab.

Projects can be up to 256 MiB. For audio and video, CheigaTool includes up to 120 MiB of source media in the project. Keep any files listed as linked and select the originals when asked.

**Export a copy** when you want a finished PNG, MP4 or PDF to send to someone else. **Export centre** shows which results still need saving. A project can retain hidden layers and original documents.

</details>

## Use the keyboard

| Shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Space</kbd> | Open Quick Bar. Choose an action or press its number from 1 to 6. |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> | Choose what to do with a copied image, file, link or text while CheigaTool is running. |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> | Find a tool by task. Star a favourite to keep it on Home. |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | See running exports and find saved files. |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Save the current tab as an editable project. |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | Open a project in a new tab. |
| <kbd>Ctrl</kbd> + <kbd>Tab</kbd> | Switch between open tabs. |

## Install and update

- **First install** — Download the [Windows x64 installer](https://github.com/Benzoylmethyl/CheigaTool-Releases/releases/latest) under **Assets**. CheigaTool uses Microsoft Edge WebView2. The installer has no Windows publisher certificate, so you may see an unknown publisher warning. [Check your download](SECURITY.md#check-a-download) before running it.
- **Updating** — Save your work and choose **Updates → Update and restart**. The installed app also checks on launch and verifies signed updates. You can keep your existing installation.
- **Prefer the system tray?** Turn it on in Settings. Starting at Windows sign-in is a separate choice. Choose **Quit CheigaTool** from the tray menu to close the app completely.
- **What changed?** Open **Updates** to check your installed version and browse the highlights offline. [Read the full release notes](https://github.com/Benzoylmethyl/CheigaTool-Releases/releases).

<details>
<summary><strong>Which file do I download from GitHub?</strong></summary>

Choose the file ending in **`-setup.exe`**. The app handles the signature and update manifest automatically. The notices ZIP contains library licences. This repository holds Windows releases and documentation. GitHub’s generated source archives only contain the repository files.

</details>

## Privacy and AI

<details>
<summary><strong>Which actions use the internet?</strong></summary>

Editing, text recognition and ordinary file conversion run locally. The clipboard shortcut reads only when you ask and keeps no clipboard history. Change or disable the shortcut in **Settings → Paste from any app**.

Update checks contact GitHub. Optional AI model downloads use GitHub or Hugging Face. Link downloads, YouTube transcripts and web requests contact the selected service. Export history lasts for the session. **Restore work on startup** controls local workspace recovery separately.

</details>

<details>
<summary><strong>Do the AI tools cost extra?</strong></summary>

No. Upscaling and background removal use about 5 MB each. Object erasing uses a separate model that you provide. Local subtitles and transcription share one 60 MB download. You can remove models from the app. Large upscales can take several minutes on a CPU. Speech recognition supports recordings up to two hours and requires the [Microsoft Visual C++ Redistributable for x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

YouTube transcripts need an internet connection and an available caption track. You can copy the text or save TXT, SRT or VTT without downloading the video.

</details>

## Help

[Report a bug](https://github.com/Benzoylmethyl/CheigaTool-Releases/issues/new) with your Windows and CheigaTool versions. Keep private files out of public issues. For security concerns, [send a private report](https://github.com/Benzoylmethyl/CheigaTool-Releases/security/advisories/new).

### Credits

Each release includes library notices. [FFmpeg source and build information](https://github.com/Benzoylmethyl/CheigaTool-Releases/releases/download/v0.4.3/ffmpeg-win64-20261121-SOURCES.md) is available separately. Platform icons come from [Simple Icons](https://simpleicons.org/), [Coub](https://coub.com/) and [Streamable](https://streamable.com/). Marks belong to their respective owners.
