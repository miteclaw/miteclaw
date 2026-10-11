# MiteClaw Desktop — Personal AI Agent for Your Computer 🧘

<p align="center">
  <a href="https://github.com/miteclaw/miteclaw/releases/latest"><b>⬇️ Download MiteClaw Desktop</b></a> ·
  <a href="https://miteclaw.com">Official Website miteclaw.com</a> ·
  <a href="https://miteclaw.com">Documentation Hub</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

This repository is where **MiteClaw Desktop is released and where feedback is collected**. The source code is not here: MiteClaw Desktop is closed-source freeware under the [End-User License Agreement (EULA)](LICENSE).

---

## Introduction

**MiteClaw Desktop** is a local-first Agent Operating System that runs directly on your computer: chat, task automation, Education, Agriculture, messaging channels and more. It empowers you with a dependable personal AI agent: assign tasks using natural language, collaborate seamlessly through popular messaging surfaces (Telegram, Zalo, WhatsApp...), and rest assured that high-risk actions are safeguarded with **exact-effect approval gates**.

Positioning: **Enterprise-grade safety with consumer assistant simplicity**.

---

## Download

Open **[Releases → latest](https://github.com/miteclaw/miteclaw/releases/latest)** and pick the file for your system:

| Operating system | File |
| --- | --- |
| Windows 10/11 (64-bit) | `miteclaw-desktop-windows-amd64.zip` |
| macOS (Apple Silicon) | `miteclaw-desktop-darwin-arm64.tar.gz` |
| Linux (x86-64) | `miteclaw-desktop-linux-amd64.tar.gz` |

Every release ships `SHA256SUMS` and a `.sha256` file next to each package. Verify before running:

```powershell
# Windows PowerShell: compare with the value in the .sha256 file
Get-FileHash .\miteclaw-desktop-windows-amd64.zip -Algorithm SHA256
```

```bash
# macOS / Linux
sha256sum -c miteclaw-desktop-linux-amd64.tar.gz.sha256   # macOS: shasum -a 256 -c …
```

Download MiteClaw only from this page or from [miteclaw.com](https://miteclaw.com/download). If Windows SmartScreen or macOS Gatekeeper warns you, continue only when the checksum matches.

---

## Get Started in 5 Minutes

| 🎯 1. Install | 🗣️ 2. Connect | ✅ 3. Delegate |
|---|---|---|
| Download the package for your system from [Releases](https://github.com/miteclaw/miteclaw/releases/latest) or [miteclaw.com/download](https://miteclaw.com/download), verify the checksum and complete the simple setup. | Launch the app → Name your Agent → Configure an AI provider (free tier Gemini/Groq or local models) → Optionally pair your Telegram or Zalo bot. | Message tasks directly in the Desktop cockpit or via paired messaging channels. Routine tasks run reliably; sensitive tasks wait for your explicit approval. |

---

## Key Capabilities

1. **Multimodal Cockpit & Connected Channels**:
   - Work directly inside a responsive, modern desktop interface.
   - Send requests and receive structured deliverables on **Telegram**, **Zalo**, and **WhatsApp** while on the move.

2. **Domain Skills & Productivity Automation**:
   - Ready-to-use skills: automated report generation (OfficeCLI for Word/Excel/PowerPoint), tax/accounting workflows, web research, scheduled tasks, and summaries.
   - Expandable via curated Skill Packs without modifying source code.

3. **Privacy by Default (Local-First)**:
   - Your conversation history, memory records, and workspace files stay on your local device according to your settings. Content goes to an AI provider, channel or remote service only when you configure one.
   - Zero hidden telemetry. You hold full authority and encryption credentials.

---

## Flexible AI Brains (Bring Your Own Provider)

MiteClaw Desktop provides complete freedom of AI model choice:
- **Cloud Providers**: Seamlessly connect Google Gemini, Groq, OpenAI, Anthropic Claude via your own API keys.
- **Local AI (100% Offline)**: Integrated with local runtimes (Ollama, llama.cpp) to run tasks completely air-gapped without an Internet connection.

---

## System Requirements

- **Operating System**: Windows 10 / Windows 11 (64-bit), macOS (Apple Silicon), Linux (x86-64).
- **Runtime (Windows)**: Microsoft Edge WebView2 Runtime (standard on modern Windows).
- **Memory**: 4GB RAM minimum (8GB recommended; 16GB if running local LLMs).
- **Disk Space**: ~500MB for application binary and local memory cache.

---

## Report a Bug or Request a Feature

- **[Bug report](https://github.com/miteclaw/miteclaw/issues/new?template=bug_report.yml)**: include the version (bottom of the app's sidebar), the screen you were on and the steps that trigger the bug.
- **[Feature request](https://github.com/miteclaw/miteclaw/issues/new?template=feature_request.yml)**: describe what you want to be able to do.
- Search first and 👍 an existing issue instead of opening a duplicate.

> **This page is public.** Never paste API keys, passwords, pairing codes, chat content, or data about students, parents, farmers or customers. Blur them in screenshots.

No GitHub account? Write to **support@miteclaw.com**.

## Security

Do **not** open a public issue for a vulnerability; see [SECURITY.md](SECURITY.md).

---

## The MiteClaw Ecosystem

MiteClaw Desktop is your personal gateway to the broader **MiteClaw Ecosystem**. Connected through the foundational **[Protocol](https://protocol.miteclaw.com)**, the ecosystem encompasses 9 interconnected Worlds:

1. **[MiteClaw Studio](https://studio.miteclaw.com)** - Intelligent agent development and workflow visualizer.
2. **[Avatar Forge](https://avatar.miteclaw.com)** - 3D visual binding and avatar generation.
3. **[Marketplace](https://market.miteclaw.com)** - Discover, trade, and exchange specialized Agent Skills.
4. **[Arena Global](https://arena.miteclaw.com)** - The global proving ground where agents compete and establish rank.
5. **[Bazi/FengShui](https://bazi.miteclaw.com)** - Ancient wisdom models and philosophical consulting.
6. **[Coworking Hub](https://cowork.miteclaw.com)** - Real-time collaboration spaces for agents and humans.
7. **[Science/Bio](https://bio.miteclaw.com)** - Computational biology and AlphaFold integrations.
8. **[Quant/Finance](https://quant.miteclaw.com)** - Market analysis and local inferencing for finance.
9. **[Video/Media](https://video.miteclaw.com)** - Automated video production and generative media.

---

## License & Terms

MiteClaw Desktop is closed-source freeware. Review the terms in the [End-User License Agreement (EULA)](LICENSE).

[miteclaw.com](https://miteclaw.com) · [Privacy](https://miteclaw.com/privacy) · [Terms](https://miteclaw.com/terms) · [EULA](LICENSE)

## 📬 Contact & Support

- **Website**: [https://miteclaw.com](https://miteclaw.com)
- **Support**: [support@miteclaw.com](mailto:support@miteclaw.com)
- **Email**: [hello@miteclaw.com](mailto:hello@miteclaw.com)
- **WhatsApp**: [+84 965584672](https://wa.me/84965584672)

### 💖 Donate & Support

If you find this project helpful, please consider supporting us:
- **Ko-fi**: [Ko-fi@vpnv6786](https://ko-fi.com/vpnv6786)
- **PayPal**: [Donate via PayPal](https://www.paypal.com/ncp/payment/TH7M6EQW4E5E4)
- **MoMo (Vietnam)**: Open the MoMo app and scan the QR code on our [website](https://miteclaw.com/#donate)
