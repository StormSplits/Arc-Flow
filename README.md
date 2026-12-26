# Arc Flow

Voice dictation for Windows. Press a hotkey, speak, and Arc Flow types clean,
punctuated text into the app you're using: your browser, editor, chat, email
or IDE. It runs on your own PC by default, so your voice and text stay there
unless you choose a cloud provider.

**[Download for Windows](../../releases/latest)** · [Website](https://arcflowapp.vercel.app/) · [Discord](https://discord.gg/9cfQAfPJby) · [Report a bug](../../issues/new?template=bug_report.yml)

![The Arc Flow home page with dictation stats and history, and the small dictation bar listening](assets/arc-flow-cover.png)

Dictation in Arc Flow is free, permanently. There is no account, subscription
or paywall. It is not open source: this repository is for downloads,
documentation, bug reports and feature requests, and does not contain the
app's source code. See [LICENSE](LICENSE).

## Contents

- [What's new](#whats-new)
- [Features](#features)
- [Hotkeys](#hotkeys)
- [Models and providers](#models-and-providers)
- [Privacy](#privacy)
- [Getting started](#getting-started)
- [Download](#download)
- [Updating and uninstalling](#updating-and-uninstalling)
- [Reporting a bug](#reporting-a-bug)
- [Requesting a feature](#requesting-a-feature)
- [Support](#support)
- [Support the project](#support-the-project)
- [License](#license)

## What's new

These are finished and arrive with the next release. They are not in the
current download yet.

- **A new design** for the whole app, with a simpler, searchable Settings page.
- **More speech models**, both on your PC and from cloud providers. The
  [full list](#models-and-providers) is below.
- **Works with your graphics card.** Whisper can use NVIDIA, AMD and Intel
  graphics, and falls back to the processor.
- **Recordings you can replay.** Each dictation is kept on your PC, so you can
  listen to it, transcribe it again or delete it.
- **Failed dictations are kept.** If transcription fails, Arc Flow saves the
  recording and any text it has, and offers Retry.
- **Safer cleanup.** If the cleaned text drifts from what you said, Arc Flow
  uses your original words.
- **Models load when needed** and leave memory when you stop dictating. You can
  also keep them ready.
- **Your own model folders**, so large models can live on another drive.
- **A pause shortcut you can change.**
- **Your clipboard comes back** after a paste, including pictures and files.

## Features

**Dictate anywhere.** One hotkey starts and stops dictation in any app that
accepts typing. A small bar shows that Arc Flow is listening.

**Edit by voice.** In Command Mode, select text and say what to change: "make
this more formal", "summarize this", "translate to Hindi".

**Take notes from any app.** Notes Mode saves what you say as a titled note.
The built-in editor lets you format and organize them.

**Get clean text.** Cleanup removes filler words, fixes punctuation and grammar,
and follows spoken corrections such as "no, make that five". Choose None,
Light, Medium or High.

**Sound like yourself.** Set a different tone for personal messages, work
messages and email.

**Teach it your words.** Add names, jargon and product terms to the Dictionary.

**Expand snippets.** Say a short phrase to insert saved text. Smart snippets
expand only where they fit the sentence. Always snippets expand every time.

**Speak Hinglish.** Mix Hindi and English and get Roman script, not a
translation.

**Look back.** Home shows your history, word count, speed and streak.

## Hotkeys

| Default | What it does |
|---|---|
| `Ctrl + Space` | Start dictating. Press again to stop and insert the text. |
| `Ctrl + D` | Command Mode. Select text first, then say how to change it. |
| `Ctrl + Q` | Notes Mode. Dictate a new note from any app. |
| `Ctrl + Win` | Turn the other shortcuts off or on, for example while gaming. |

Change them in **Settings > Hotkeys**. A mouse side button works too.

## Models and providers

You choose separately where speech recognition and text cleanup run.

| | On your PC | Cloud, with your own API key |
|---|---|---|
| **Speech to text** | Whisper, Parakeet, Cohere Transcribe 2, Rumble-2-Flash, Qwen3-ASR, Omnilingual ASR, Nemotron Streaming | OpenAI, Google Gemini, Groq, Deepgram, ElevenLabs, Mistral, Cohere, AssemblyAI, Speechmatics, Sarvam AI, Reson8, or a custom OpenAI-compatible service |
| **Cleanup and Command Mode** | Built-in engine with Gemma, Qwen, Phi and other models, or your own Ollama models | OpenAI, Anthropic, Google Gemini, Groq, DeepSeek, or a custom OpenAI-compatible service |

Arc Flow checks your PC's hardware and suggests models that suit it. After a
model is downloaded, on-device dictation works offline.

## Privacy

| Mode | Where your voice and text go |
|---|---|
| **On-device** (default) | Nowhere. Everything is processed on your PC. |
| **Cloud** (optional) | Straight to the provider you chose, using your API key. They never pass through an Arc Flow server. |

- API keys are kept in Windows Credential Manager.
- History, recordings and notes stay on your PC. You can delete them at any time.
- Arc Flow checks for updates, and sends anonymous counts of installs, active
  users and updates. They never contain your voice, text or keys, and you can
  turn them off in **Settings > Privacy**.
- Crash reports are off by default. Even when on, they stay on your PC until
  you choose to send one.

The full details are in the [privacy policy](PRIVACY_POLICY.md).

## Getting started

1. [Download](../../releases/latest) and run the installer.
2. Allow microphone access.
3. Choose where speech recognition runs: on your PC or with a cloud provider.
4. Choose a cleanup model, or skip it and get your exact words.
5. Confirm your hotkey, then press it in any app and speak.

Windows blocks typing into apps that run as administrator, so dictation can't
insert text there.

## Download

Get the Windows installer (`.exe`) from the [Releases](../../releases/latest)
page. GitHub shows a SHA-256 checksum next to each file. To check your
download, run this in PowerShell and compare the result:

```powershell
Get-FileHash ".\<installer>.exe"
```

Arc Flow doesn't have a paid Windows signing certificate yet, so Windows
SmartScreen may warn you the first time you run the installer. Only install
files from this page or the [Arc Flow website](https://arcflowapp.vercel.app/).

## Updating and uninstalling

Arc Flow tells you when an update is ready and installs it for you. Updating
inside the app keeps your models, history, notes, dictionary, snippets and
settings.

If you update by running a downloaded installer over version 0.2.8 or older,
choose **Do not uninstall** when it asks. The other choice removes the old
version together with its data.

Uninstalling Arc Flow deletes its data from your PC.

## Reporting a bug

Found something broken? Please [open a bug report](../../issues/new?template=bug_report.yml).
The form will ask for your app version, OS version, installation type, and
steps to reproduce — that's the information that gets it fixed fastest.

If the app crashed outright, use the
[crash report template](../../issues/new?template=crash_report.yml) instead
— it asks for a few crash-specific details (what you were doing, the error
message, and the crash log) that a regular bug report doesn't.

## Requesting a feature

Have an idea or a workflow Arc Flow doesn't support yet? Open a
[feature request](../../issues/new?template=feature_request.yml). Tell me
the problem you're trying to solve, not just the solution you have in
mind — it helps me design something that fits well with the rest of the app.

## Including logs and screenshots safely

Logs and screenshots are genuinely helpful, but please check them before
attaching:

- **Redact API keys or tokens** if a log line ever shows one (Arc Flow's own
  logs shouldn't print keys, but double-check custom-endpoint configs).
- **Don't paste dictated audio transcripts or note content** if it's
  personal or sensitive — a description of what happened is usually enough.
- **Crop screenshots** to the relevant window/dialog rather than your full
  desktop, if your desktop has personal information visible.
- Arc Flow keeps a log file on your PC. You can turn it off with **Session
  log** in **Settings > Diagnostics**.

## Support

For general "how do I…" questions, see [SUPPORT.md](SUPPORT.md). For bugs
and feature requests, use the issue templates above. For anything
sensitive — security reports, account or licensing issues, accidental
exposure of private data — do **not** open a public issue; see
[SECURITY.md](SECURITY.md) instead.

## Security

Please report vulnerabilities and other sensitive issues privately rather
than through a public GitHub issue. Full instructions are in
[SECURITY.md](SECURITY.md).

## Support the project

Arc Flow's dictation will always be free. If it's useful to you and you'd
like to help keep it that way, you can support development on Ko-fi:

**[☕ Support Arc Flow on Ko-fi](https://ko-fi.com/stormdecrypts)**

This is entirely optional — nothing in the app is gated behind it, and it
never will be.

## Changelog

Release-by-release history of what's shipped is in
[CHANGELOG.md](CHANGELOG.md), and every release on the
[Releases](../../releases) page includes its own detailed notes.

## Who made this

I designed and built Arc Flow.

[**Rudransh Singh**](https://www.linkedin.com/in/rudransh-singh255/) helped
with development. [**Shubham Chauhan**](https://www.linkedin.com/in/shubham-chauhan-2306a6234/)
helped with marketing.

## License

Arc Flow is free to use, but it is **proprietary, closed-source software**.
This repository contains no application source code — only documentation,
issue templates, and release artifacts. See [LICENSE](LICENSE) for the full
terms governing your use of the compiled application.
