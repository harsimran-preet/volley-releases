# Volley for macOS

Select their message. Press **⌥ Option + R**. Get your reply, in your voice, pasted right where your cursor was. Works in WhatsApp, Slack, LinkedIn, Gmail and any other app. Already wrote something yourself? Select it and press **⌥ Option + W** for a sharper version in its place.

**[getvolley.vercel.app](https://getvolley.vercel.app)** · **[Download the latest Volley.dmg](https://github.com/harsimran-preet/volley-releases/releases/latest/download/Volley.dmg)** · macOS 13 or later (13.3 for local models) · Apple Silicon and Intel

## Install

1. Open `Volley.dmg` and drag Volley into Applications.
2. Open Volley. This early build isn't notarized by Apple yet, so the first time macOS blocks it: go to **System Settings → Privacy & Security** and click **Open Anyway**.
3. Allow **Accessibility** when the setup window asks. Volley needs it to read your selection and paste the reply.
4. Choose where your replies are written:
   - **A cloud model:** add an API key from [Anthropic](https://console.anthropic.com/), [Google AI Studio](https://aistudio.google.com/apikey), [OpenAI](https://platform.openai.com/api-keys) or [OpenRouter](https://openrouter.ai/keys). With OpenRouter, one key covers models from many vendors, and your prompt passes through OpenRouter to a host of the model you pick.
   - **On this Mac:** no key. Pick a model and click **Download**. Replies are written on your Mac and the prompt never leaves it. Needs macOS 13.3 or later.

### Local models (On this Mac)

Choose **On this Mac** as the provider in onboarding or in Settings → Model. Volley lists six open models in Small, Medium and Large tiers, from Gemma 4 E2B (3.1 GB) to Qwen 3.6 35B A3B (22 GB). Each shows whether it runs well with your Mac's memory, and the best fit is marked.

- **Download** a model, **Cancel** it (the next Download picks up where it stopped), **Use** to switch between the ones you have, and **Delete** to get the space back.
- To use another model, paste a public Hugging Face repo or a link to a single-file `.gguf` under **Add from Hugging Face**.
- Every download is checked against a SHA-256 before use. The first local download also fetches the llama.cpp engine (16 MB) from its official GitHub release.
- The model loads on the first reply that needs it and frees its memory after 10 idle minutes (adjustable in Settings).

The only network traffic local models add is what you start: model downloads and repo lookups on Hugging Face, and the one-time engine download from GitHub. Cloud providers keep working on macOS 13.0.

### Optional permissions

Volley works with Accessibility alone. Two features ask for more, and only when you turn them on:

- **Calendars**, for *Calendar availability* (Settings → Voice, off by default). Volley reads only the start and end times of your busy events for the next few days, so a reply can suggest a time that works. Event titles, attendees and notes are never read.
- **Full Disk Access**, for importing your iMessage history (Settings → Memory → Import history), so replies sound like you from day one. The Messages database is opened read-only, and the imported text stays on your Mac. Importing a WhatsApp *Export chat* file needs no extra permission.

Volley updates itself: it checks this repository's latest release in the background and offers new versions from its menu-bar icon.

## What's here

This repository only hosts builds. Each [release](https://github.com/harsimran-preet/volley-releases/releases) has:

- `Volley.dmg`: the installer.
- `Volley_<version>_universal.dmg`: the same installer, versioned.
- `Volley.app.tar.gz`, `.sig` and `latest.json`: used by the in-app updater. You don't need these.

Release notes are on each release.
