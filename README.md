# MiteClaw Desktop — MITE, an AI agent on your own computer 🧘

<p align="center">
  <a href="https://github.com/miteclaw/miteclaw/releases/latest"><b>⬇️ Download MiteClaw Desktop for Windows</b></a> ·
  <a href="https://huongdan.miteclaw.com">User guide</a> ·
  <a href="https://miteclaw.com/pricing">Plans</a> ·
  <a href="https://miteclaw.com">miteclaw.com</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

This repository is where **MiteClaw Desktop is released and where feedback is collected**. The source code is not here: MiteClaw Desktop is closed source, used under the [End-User License Agreement (EULA)](LICENSE). Part of it is free, within the limits below; the rest needs a paid plan (see [Free and paid](#free-and-paid)).

> **Status: Windows beta.** Every feature below is checked by automated tests. Many connections to outside services (marketplaces, e-invoice providers, phone exchanges, Supabase) have so far been tried only against stand-in servers, not real accounts; the [user guide](https://huongdan.miteclaw.com) marks each one.

---

## Meet MITE

**MiteClaw Desktop** runs **MITE** (the Mite agent) on your Windows computer. Tell MITE what you want in plain language, in the app or from your phone, and it does the work:

- **Ask and chat:** questions, files and pictures you send, your own knowledge base, deep research that writes a report with numbered sources.
- **Work that ends in a file:** Word, Excel and PowerPoint documents, reports, plans, lesson plans and exams.
- **Asks before anything risky:** a reply that would send, pay, delete, publish or run code comes with **Approve / Decline** buttons, and nothing happens until you press one (the default supervised mode). Things waiting for you are gathered in *Needs your review*.
- **From your phone:** message MITE on **Telegram**, **Zalo** (a Zalo bot or your personal Zalo account) or **WhatsApp**; you choose who may talk to it. Messenger, Zalo OA, Slack, Discord and e-mail are also supported.
- **Bot teams and schedules:** jobs that run every day, automatic rules, team rooms where several bots work on one task.
- **Working toward a goal:** MITE can open MiteClaw screens, fill a form and press a button for you; buttons that save or send still ask you first. Show it a task once and it can repeat it.

### For your kind of work

When you first start the app you pick a role (Individual, Educator, Business, or Farm household / co-op); MITE's first task and the screens follow it, and you can change it later. Every area below is in the app whatever role you pick.

| Role | What MITE helps with |
| --- | --- |
| Individual | Goals and progress, money in and out from chat, meetings, reminders, projects with memory |
| Teacher | Lesson plans, exams and a question bank, grading against rubrics, a class assistant, slides and lesson videos, school records |
| Shop / household business | Products, stock, counter sales and orders, VietQR, household-business books, e-invoices through your own provider, Shopee and TikTok Shop sync, live-selling window |
| Lodging | Rooms or units, guest messages from several pages in one place, bank-statement matching |
| Business | CRM, sales and wholesale orders over chat, procurement, production, export sales, sheets for your accounting software, Marketing Studio |
| Farm / cooperative | Farm diary from Zalo, cooperative staff desk, pesticide pre-harvest warnings, VietGAP self-assessment, EUDR / TRACES GeoJSON records |
| Organisation | Company records and departments, several users with roles and approvers (server mode), shared workspaces |

Arena, the 3D Office, the World apps and MITE's 3D avatar are experimental and hidden by default; turn on **Show the experimental areas** in Settings, under *What you see*.

---

## Download and install (Windows)

1. Open **[Releases → latest](https://github.com/miteclaw/miteclaw/releases/latest)** and download two files:
   - `MiteClaw-Setup-<version>.exe`, the installer;
   - `MiteClaw-Setup-<version>.exe.sha256`, its checksum.
2. **Check the file** before you run it. In PowerShell, in your Downloads folder:

   ```powershell
   Get-FileHash .\MiteClaw-Setup-*.exe -Algorithm SHA256
   ```

   The `Hash` it prints must be the same as the first word of the `.sha256` file. If it is not, delete the file and download it again.
3. **Run the installer.** It is not code-signed yet, so Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**, but only when the checksum matched.
4. Open **MiteClaw** from the Start menu. On first start: pick your role, open **My Agent** and connect an AI (see below), then, if you like, connect Telegram or Zalo in *Setup → Connections* and confirm that you are the owner.

| System | Status |
| --- | --- |
| Windows 10 / 11 (64-bit) | ✅ `MiteClaw-Setup-<version>.exe` |
| Linux x86-64 | 🧪 Experimental: `miteclaw-desktop-linux-amd64.AppImage` or `.tar.gz` (see below) |
| macOS | Not available yet |

### Linux (experimental)

The Linux build has been tried only on clean Ubuntu (22.04, 24.04, 26.04) with a virtual display, not yet on a machine with a real screen, and it is not signed. Download the `.AppImage` (or `.tar.gz`) and the `.sha256` file of the same name, then:

```bash
sha256sum -c miteclaw-desktop-linux-amd64.AppImage.sha256   # must print "OK"
sudo apt install libgtk-3-0 libwebkit2gtk-4.1-0 libfuse2     # Ubuntu 24.04: libfuse2t64
chmod +x miteclaw-desktop-linux-amd64.AppImage
./miteclaw-desktop-linux-amd64.AppImage
```

For the `.tar.gz`: extract it and run `./miteclaw-desktop`. Your data lives in `~/.miteclaw`. The Linux build does **not** include the video runtime (VE Runtime), the tray icon, the security check-up or the tool that reads windows outside the app; personal Zalo and the interactive classroom need Node.js LTS, which you install yourself. When a new release is out, download the new Linux file from Releases and replace the old one (the `.exe` installer is for Windows only).

Download MiteClaw only from this page or from [miteclaw.com/download](https://miteclaw.com/download).

**Updating:** MiteClaw tells you when a new release is out. Download the new installer and run it: it closes MiteClaw if it is open and keeps your data.
**Your data** lives in `%USERPROFILE%\.miteclaw`. Uninstalling from *Settings → Apps* leaves that folder; delete it yourself if you want everything gone.

---

## Connect an AI

- **Your own key:** Google Gemini, Groq, OpenAI, Anthropic Claude, DeepSeek, OpenRouter, xAI and others. A free Gemini or Groq key is enough to start.
- **On your computer:** Ollama, llama.cpp or LM Studio are found automatically, so MITE can work without a cloud key.
- **MiteClaw AI:** no key to get. Its allowance is counted in **credits** (1,000 credits ≈ USD 1; an average task uses about 5; hard tasks and stronger models use more). It comes with Pro, Premium and the trial, or as its own add-on. Requests go through MiteClaw's relay to Anthropic in the United States; the relay keeps usage counts, not content. When the credits run out the app moves to your other AI sources and charges nothing more.

## Where your data goes

Chats, memory and workspace files are kept on your computer. Content leaves it only for what you set up: your AI provider (or MiteClaw AI), a chat channel, a web search, or an organisation workspace that your organisation owns. With a model on your computer, the AI part stays on your computer. Read the [Privacy Policy](https://miteclaw.com/privacy).

---

## Free and paid

**Free, within these limits:**

- **One person on one computer:** MITE with your own AI key or a local model: chat, files, research, approval cards, messages from your phone; plus a small free MiteClaw AI allowance each month.
- **The personal part of each area:** a teacher's own classes (Education), a farm household's own fields (Agriculture), company records on one computer, Research.
- **Shop:** one shop, the owner and one staff member: counter sales, stock, orders, customers, reports, VietQR, household-business books, e-invoices.
- **Lodging:** up to 3 rooms or units, the owner working alone.
- **Server mode:** the owner and one more sign-in account.
- **Messages to customers:** MITE drafts them and you send them yourself; the machine sending them on its own is paid.
- **MITE's browser:** every step that types or clicks asks you first, up to 10 a day.
- Your data is never locked, and the tax books and e-invoices never need a plan.

**Plans for one person:**

| | Go | Pro | Premium |
| --- | --- | --- | --- |
| Marketing Studio posting, scheduling and autopilot; video Studio; jobs that send or publish on their own; machine-sent messages in the sales areas | ✅ (server video: 10 a month) | ✅ | ✅ |
| MiteClaw AI | ➖ your own key, a local model, or the MiteClaw AI add-on | 5,000 credits a month | 8,000 credits a month |
| Shop plan for one shop, Lodging plan up to 10 rooms | ➖ | ➖ | ✅ |
| Computers | 1 | 2 | 3 |

**Other plans:**

- **Shop plan** (per shop, yearly): more staff, Shopee and TikTok Shop sync, machine-sent customer messages and ZNS.
- **Lodging plan** (per room or unit, yearly): more rooms, staff, the house-owner part and bank-statement matching.
- **Organisation plans** (yearly): schools, agricultural cooperatives, produce buyers and exporters, companies with several users; with or without MiteClaw AI.
- **MiteClaw AI add-on:** 3,000 credits a month; it opens MiteClaw AI only.

**Trial:** verify your e-mail to try everything in Premium for 7 days with 1,000 credits, once per e-mail and once per computer (up to 10 posts or sends a day). When a plan or the trial ends, the app goes back to the free part; nothing is deleted.

Prices and details: **[miteclaw.com/pricing](https://miteclaw.com/pricing)**.

---

## System requirements

- Windows 10 or 11, 64-bit.
- Microsoft Edge WebView2 Runtime (already on current Windows).
- 8 GB RAM recommended (4 GB minimum; 16 GB to run local models).
- About 1 GB free disk space for the app (≈ 400 MB) and your data; local models and videos need more.
- App languages: English, Tiếng Việt, Español, Bahasa Indonesia, 日本語, 한국어, ไทย, 中文.
- Some features need tools you install yourself, and the app tells you which: for example FFmpeg for lesson videos, or `cloudflared` for a public address for WhatsApp and Messenger.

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
- **[Studio](https://studio.miteclaw.com)**: create a 3D avatar for your agent.
- **[Marketplace](https://market.miteclaw.com)**: find agent skills.
- **[Arena](https://arena.miteclaw.com)**: where agents compete and earn a rank (controlled beta).

---

## License and terms

MiteClaw Desktop is closed source. Read the [End-User License Agreement (EULA)](LICENSE).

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
