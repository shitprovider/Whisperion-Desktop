<div align="center">

![Whisperion](assets/whisperion.svg)

**English** · [Русский](README.ru.md)

</div>

# Offline dictation for Windows

Dictate in English or Russian right in your editor, messaging app, or AI chat. **Whisperion** can also transcribe recordings and turn voice notes into task lists.

Run speech recognition on your CPU or GPU **(CUDA or Vulkan)**. Once the model is downloaded, you can dictate offline. You can also [dictate on a laptop and run the models on your desktop](#share-models-across-pcs).

**[Download Whisperion for Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)** · [What's new](https://github.com/shitprovider/Whisperion-Desktop/releases/latest) · [Changelog](CHANGELOG.md)

Whisperion currently runs on **Windows 10 and 11 (x64) only**. Support for macOS on Apple silicon is planned.

[Choose a model](#which-speech-model-should-i-use) · [Vocabulary and replacements](#sync-vocabulary-and-replacements-across-two-pcs) · [Text editing](#edit-your-transcript) · [Audio and video](#transcribe-audio-and-video) · [Where your data goes](#where-do-my-audio-and-text-go)

## Voice typing with a hotkey

Press **Ctrl+Space**, speak, then press it again to paste. You can change the shortcut or switch to push-to-talk. In automatic mode, tap to toggle recording or hold and release to finish.

![Compact and expanded widgets during recording, transcription, and text editing](assets/widgets.gif)

*Recorded in version 2.4 · [See the widget in version 2.5](assets/widget.png)*

The compact widget shows your mic activity. Expand it to see the timer and transcript. The **Voice reactive** glow follows your voice and changes color as Whisperion transcribes and edits your text.

Choose light or dark mode under **Preferences → Interface → Color mode**, or select System to match Windows.

Hover over the narrow sidebar or move keyboard focus to it to see section names. The page stays in place.

## Which speech model should I use?

Whisperion takes its name from **Whisper**. The built-in catalog now includes 11 speech models with 47 weight options.

| What you need | What to try |
| --- | --- |
| Everyday dictation in English or Russian | **GigaAM v4 Q8_0** (255 MB) handles both languages and adds punctuation. |
| Multilingual dictation or vocabulary hints for names and technical terms | **Whisper Large v3**. If speed matters, compare **Large v3 Turbo** on the same recordings. |
| Speech translation into English | Enable translation with **Whisper Large v3**. [Turbo returns the original language](https://github.com/openai/whisper#command-line-usage). |

On a fresh install, built-in mode downloads GigaAM v4 Q8_0 and defaults to CPU. Open **Models** to retry a download, switch to your GPU, or try Parakeet and Qwen3-ASR.

![Whisper Large v3 and Parakeet Ultra on this PC, with more models available for download](assets/models.png)

**What affects accuracy?** Larger Whisper models generally make fewer errors but need more memory. Language matters, too. For Russian dictation, a compact model like [GigaAM v4](https://github.com/handy-computer/transcribe.cpp/blob/v0.6.0/docs/models/gigaam-v4-e2e-rnnt.md) can outperform a larger multilingual model.

**Which weights should I pick?** Heavier quantization reduces memory use and can cost accuracy. For the same model, Q8 keeps more precision than Q4 but takes up more space.

Compare file sizes under [Weights](assets/weights.png). Expand a model row to switch between downloaded variants or remove files. Hover over **CPU** or **GPU** for a memory estimate. Run the built-in speed test to compare models on your PC.

## CPU, GPU and speech engines

| Speech recognition | Engine | Hardware |
| --- | --- | --- |
| Built-in Whisper | whisper.cpp | CPU, NVIDIA with CUDA, or compatible AMD and Intel GPUs with Vulkan |
| Built-in GigaAM, Parakeet and Qwen3-ASR | transcribe.cpp | CPU or compatible NVIDIA, AMD and Intel GPUs with Vulkan |
| Whisper in Docker | faster-whisper | CPU or NVIDIA with CUDA |

## Sync vocabulary and replacements across two PCs

**Vocabulary** gives Whisper hints about names and technical terms. GigaAM, Parakeet and Qwen3-ASR don’t use these hints in Whisperion. **Replacements** work with any speech model, even when text editing is off. They fix the transcript just before pasting.

`Check ticket 42 on git hub.` → `Check #42 on GitHub.`

In this example, one rule changes both “git hub” and “git-hub” to GitHub. Another uses a regular expression to turn “ticket 42” into “#42”.

In **Replacements**, click **Test rules** and enter a sample to see the result and match count before your next dictation.

![Replacement rules for GitHub and TypeScript](assets/replacements.png)

Open **Replacements** from any section. Match whole words, preserve case, or add the current date `{DATE}` and time `{TIME}` to a template.

![Personal vocabulary and a punctuation example for Whisper](assets/dictionary.png)

**One set of terms and rules.** Add a project name on your laptop and it shows up on your desktop. Enable sync under **Connection** on both PCs. Whisperion merges your lists, including disabled rules, then syncs edits and deletions in both directions.

Sync is off by default and limited to one pair. Other PCs can use the same speech models without gaining access to your lists. You can also export a copy as JSON.

## Edit your transcript

A separate text model can remove false starts, fix punctuation, or turn a rough voice note into an email. Run it after every dictation or assign a separate hotkey for the times you need it.

![Post-processing models available for download](assets/postprocessing.png)

**Custom instructions.** Under **Text and paste → Editing**, choose a preset or write your own instructions. Try “Make a task list. Keep the names and deadlines.” The built-in Qwen3.5 and Gemma models run via llama.cpp and follow custom instructions. Spokenly Cleanup 1 and Loqira GEC 0.8B use fixed instructions.

![Custom editing instructions and a sample transcript](assets/preset.png)

**Cloud and enterprise APIs.** You can keep speech recognition local and use a service compatible with the OpenAI Chat Completions API for editing. Go to **Models → Post-processing → Deployment → Client only · by address**. Enter the base URL and an API key if required. Choose a model from the list or enter its ID manually.

## History and paste queue

If you switch windows while dictating, you can paste the text later. Focus the destination field, then click the queued text in the widget or click **Pending**. Paste one entry at a time or the entire queue. In the compact widget, click the clipboard icon. If no text field has focus, the widget shows a warning and keeps the entry queued.

Click a date to collapse or expand the day. The count stays visible. To scroll a long list, click the mouse wheel and move up or down. Click again or press Esc to stop. If you have assigned a shortcut to the middle button, the shortcut takes priority.

![Yesterday’s recordings with today collapsed](assets/history.png)

Open **History** in the bottom right of the expanded widget. Pinning is optional. Click a row to copy the full text. History stays open by default, and copying leaves the queue intact.

![Copying two transcripts in a row from the widget’s history while one message stays in the paste queue](assets/history.gif)

## Transcribe audio and video

Enable recording storage in **History**. Drop a file onto the list or click **Import**. Supported audio formats include WAV, MP3, M4A, WMA and FLAC.

**Video transcription (beta).** The built-in server accepts MP4, MOV, M4V, MKV, WebM and AVI files with one audio track. Whisperion downloads FFmpeg (about 37 MiB) the first time you import a video. You’ll need a local file. Direct URL import isn’t available yet.

![The Import button in History](assets/audio-import.png)

Export video transcripts as TXT or JSON. If the model returns timestamps, you can also save SRT or VTT subtitles.

## AI agents via MCP (beta)

Connect an agent via the Model Context Protocol (MCP) to suggest replacements, add vocabulary, or transcribe files in batches. Batch transcription uses the built-in server and the agent’s local folder. Under **Connection → Agents (MCP)**, choose permissions and copy the connection command into your agent’s settings.

## Share models across PCs

Open **Connection** on the PC that runs the models and allow access. On each other PC, select **Client only** and compare the pairing codes. One connection handles both speech recognition and text editing.

![Update results for individual connected PCs](assets/connection.png)

On the host, request an update check for one or more individually paired PCs. Follow each result in its row. Sending the request does not confirm installation. Dictionary sync has a separate switch.

The host PC supplies the editing instructions by default. Each client can also use its own preset if the text model supports custom instructions. Select **Text and paste → Editing → Prompt source → Send from this PC**.

## Where do my audio and text go?

- **On this PC.** With local speech and text models, your PC handles both the recording and the transcript.
- **On your network.** When another PC handles recognition, it receives the audio. For remote editing, the client sends the transcript and, if you choose your own preset, its instructions.
- **In the cloud.** With local recognition and cloud editing, the service receives the transcript and editing instructions. The audio stays on your PC.

## How to report a problem

Open **About → Technical details → Report a problem**. Describe what you did and what happened. Review the details in the window. For speech recognition issues, you can include engine events. Leave out passwords and personal data.

Select **Send report**. The app shows a reference number when Netlify delivers your report to the developers’ private GitHub repository. You do not need an account. Whisperion never attaches recordings, transcripts or screenshots automatically. If you’re offline, select **Copy report**.

If GigaAM shows an engine error and **Restore engine** is available, select it and then start the model again. Whisperion checks the local archive and keeps the previous library folder.

## Installation and updates

This repository hosts the Windows installer, update packages, and documentation. Whisperion’s source code is private. The installer checks the signed release manifest and the package checksum. The installer itself has no Windows publisher signature, so SmartScreen may show a warning.

Get updates from GitHub without signing in or from the host PC over your local network. In **Connection**, click **Check for updates** beside a PC. For a group, click **Update multiple PCs**, select the computers and click **Check for updates**. Both sides must allow LAN updates. Each receiving PC asks for confirmation unless automatic installation is enabled. For versions before 2.3.4, update from **About** first.

[Latest release](https://github.com/shitprovider/Whisperion-Desktop/releases/latest) · [Changelog](CHANGELOG.md)
