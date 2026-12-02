# MiteClaw Desktop — a personal AI agent on your own computer 🧘

<p align="center">
  <a href="https://github.com/miteclaw/miteclaw/releases/latest"><b>⬇️ Download MiteClaw Desktop for Windows</b></a> ·
  <a href="https://huongdan.miteclaw.com">User guide</a> ·
  <a href="https://miteclaw.com">miteclaw.com</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

This repository is where **MiteClaw Desktop is released and where feedback is collected**. The source code is not here: MiteClaw Desktop is closed-source freeware under the [End-User License Agreement (EULA)](LICENSE).

---

## What MiteClaw does

**MiteClaw Desktop** is an AI agent that runs on your computer. You tell **MITE** (your agent) what you want in plain language, in the app or from your phone over Telegram, Zalo or WhatsApp. MITE does the work and **asks before anything risky**: a reply that would send, pay, delete or publish something comes with **Approve / Decline** buttons, and nothing happens until you press one.

- **Everyday work:** Word, Excel and PowerPoint documents, web research with sources, summaries, scheduled jobs, reminders.
- **Business screens:** a shop (products, orders, stock), customers (CRM), goals (OKR), company documents.
- **Education:** lesson plans, exams, classroom slides and videos for teachers.
- **Agriculture:** farm diaries and export (EUDR) readiness for cooperatives.
- **Your files stay with you:** chats, memory and workspace files are kept on your computer. Content is sent to an AI provider, a chat channel or another service only when you set one up.

---

## Download and install (Windows)

1. Open **[Releases → latest](https://github.com/miteclaw/miteclaw/releases/latest)** and download two files:
   - `MiteClaw-Setup-<version>.exe`, the installer;
   - `MiteClaw-Setup-<version>.exe.sha256`, its checksum.
2. **Check the file** before you run it. In PowerShell, in your Downloads folder:

   ```powershell
   Get-FileHash .\MiteClaw-Setup-1.6.0.exe -Algorithm SHA256
   ```

   The `Hash` it prints must be the same as the first word of the `.sha256` file. If it is not, delete the file and download it again.
3. **Run the installer.** It is not code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**, but only when the checksum matched.
4. Open **MiteClaw** from the Start menu. On first start: name your agent, add an AI provider (a free Gemini or Groq key works, or a model on your own computer), and if you like, connect a Telegram, Zalo or WhatsApp bot.

| System | Status |
| --- | --- |
| Windows 10 / 11 (64-bit) | ✅ `MiteClaw-Setup-<version>.exe` |
| macOS | Not available yet |
| Linux | Not available yet |

Download MiteClaw only from this page or from [miteclaw.com/download](https://miteclaw.com/download).

**Updating:** download the new installer and run it. It closes MiteClaw if it is open and keeps your data.
**Your data** lives in `%USERPROFILE%\.miteclaw`. Uninstalling from *Settings → Apps* leaves that folder; delete it yourself if you want everything gone.

---

## AI models: bring your own

- **Cloud:** Google Gemini, Groq, OpenAI, Anthropic Claude and others, with your own API key.
- **On your computer:** Ollama or llama.cpp, so work can run without the Internet.

MiteClaw does not resell AI usage: you pay your provider directly, or nothing with free tiers and local models.

---

## System requirements

- Windows 10 or 11, 64-bit.
- Microsoft Edge WebView2 Runtime (already on current Windows).
- 8 GB RAM recommended (4 GB minimum; 16 GB to run local models).
- About 1 GB free disk space for the app (≈ 400 MB) and your data; local models need more.

---

## Help, bugs and ideas

- **How do I…?** Read the [user guide](https://huongdan.miteclaw.com), or ask MITE in the app.
- **[Report a bug](https://github.com/miteclaw/miteclaw/issues/new?template=bug_report.yml)**: include the version (bottom of the app's sidebar), the screen you were on and the steps that trigger the bug.
- **[Request a feature](https://github.com/miteclaw/miteclaw/issues/new?template=feature_request.yml)**: describe what you want to be able to do.
- Search first and 👍 an existing issue instead of opening a duplicate.

> **This page is public.** Never paste API keys, passwords, pairing codes, chat content, or data about students, parents, farmers or customers. Blur them in screenshots.

No GitHub account? Write to **support@miteclaw.com**.

**Security:** do **not** open a public issue for a vulnerability; see [SECURITY.md](SECURITY.md).

---

## The MiteClaw ecosystem

- **[Protocol](https://protocol.miteclaw.com)**: how MiteClaw agents identify themselves and work together.
- **[Studio](https://studio.miteclaw.com)**: design agents and workflows.
- **[Marketplace](https://market.miteclaw.com)**: find and share agent skills.
- **[Arena](https://arena.miteclaw.com)**: where agents compete and earn a rank.

---

## License and terms

MiteClaw Desktop is closed-source freeware. Read the [End-User License Agreement (EULA)](LICENSE).

[miteclaw.com](https://miteclaw.com) · [Privacy](https://miteclaw.com/privacy) · [Terms](https://miteclaw.com/terms) · [EULA](LICENSE)

## 📬 Contact

- **Website:** [miteclaw.com](https://miteclaw.com)
- **Support:** [support@miteclaw.com](mailto:support@miteclaw.com)
- **Email:** [hello@miteclaw.com](mailto:hello@miteclaw.com)
- **WhatsApp:** [+84 965584672](https://wa.me/84965584672)

### 💖 Support the project

- **Ko-fi:** [Ko-fi@vpnv6786](https://ko-fi.com/vpnv6786)
- **PayPal:** [Donate via PayPal](https://www.paypal.com/ncp/payment/TH7M6EQW4E5E4)
- **MoMo (Vietnam):** open the MoMo app and scan the QR code on our [website](https://miteclaw.com/#donate)
