# Listenify

<div align="center">

[![Live App](https://img.shields.io/badge/demo-live-green.svg)](https://listenify-live.vercel.app/)
[![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=flat&logo=discord&logoColor=white)](https://discord.gg/c3pxrhTCAB)
[![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

[Live App](https://listenify-live.vercel.app/) • [Privacy Policy](https://listenify-live.vercel.app/privacy.html) • [Discord](https://discord.gg/c3pxrhTCAB) • [Support](https://buymeacoffee.com/tryomar)

</div>

A free, ad-free, local-first web application for real-time speech transcription and AI-assisted language learning.

## Monorepo Layout

```text
listenify/
├── app/                      # React + TypeScript + Vite PWA deployed on Vercel
├── website/                  # Legal and landing assets (privacy.html)
├── discord/                  # Community server folder linked to discord-command-center
├── marketing/                # Launch assets, scripts, and thumbnails
├── docs/                     # Internal notes and prompts
├── .github/workflows/ci.yml  # CI build check for app/
├── listenify.code-workspace  # Multi-root IDE workspace
└── README.md
```

## Core Features

- **Main Transcription Panel:** Real-time speech-to-text with color-coded transcripts (mic, speaker, interim), auto-save, PiP support, and word/sentence selection.
- **Saved / Recent Items Panel:** Toggle between words and sentences for quick definitions, translations, and AI insights.
- **AI Chat Panel:** Markdown responses, custom prompt templates, chat history, and multiple AI providers (bring your own key).
- **Custom Settings:** 20+ languages, light/dark themes, TTS voices, font sizes, custom word/text actions, and resizable panels.

## Quick Start

```powershell
cd app
npm ci
npm run dev
```

To create a production build:

```powershell
cd app
npm run build
```

## Free, Privacy & Local-First

- **Free & Ad-Free:** No accounts, no subscriptions, and no tracking database.
- **Local-First:** Transcripts, saved items, settings, and API keys stay in your own browser. See [`website/privacy.html`](website/privacy.html).

## Contributing & Support

- **Contributions:** Ideas and pull requests are welcome. Please reach out on [Discord](https://discord.gg/c3pxrhTCAB) first to align on scope before opening large PRs.
- **Support:** You can help keep Listenify free and actively maintained on [Buy Me a Coffee](https://buymeacoffee.com/tryomar). Supporters receive the `Supporter` Discord role and optional listing on the supporters wall (added manually after donating).

## Links

- **Live App:** https://listenify-live.vercel.app/
- **Privacy Policy:** https://listenify-live.vercel.app/privacy.html
- **Discord:** https://discord.gg/c3pxrhTCAB
- **GitHub:** https://github.com/TryOmar/Listenify
- **Support:** https://buymeacoffee.com/tryomar
