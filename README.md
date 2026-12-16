# Pavan Gokul

Development Lead at **TTG**. I lead a .NET and Angular engineering team and care about software that is simple to run, easy to maintain and worth building.

I joined TTG in 2022 as a software engineer and moved into team, project and development lead roles. These days my work is as much about architecture, delivery and developing other engineers as it is about code.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pavangokul-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pavangokul/)
[![GitHub](https://img.shields.io/badge/GitHub-Pavangokulbr-181717?style=flat&logo=github&logoColor=white)](https://github.com/Pavangokulbr)
[![Website](https://img.shields.io/badge/Website-pavangokulbr.github.io-0B0B0B?style=flat&logo=astro&logoColor=white)](https://pavangokulbr.github.io/)
[![Links](https://img.shields.io/badge/Links-linktr.ee%2Fpavangokul-43E660?style=flat&logo=linktree&logoColor=white)](https://linktr.ee/pavangokul)

## Tech stack

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=flat&logo=ionic&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat&logo=azuredevops&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=flat&logo=tauri&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)

- **Backend:** C#, .NET, Clean Architecture, EF Core, SQL Server, REST APIs
- **Frontend:** Angular, Ionic, Tailwind CSS, React
- **Cloud and DevOps:** Azure, Azure DevOps, Docker, CI/CD, Proxmox
- **AI:** LLM integrations, structured extraction, background AI processing, local models with Ollama and LM Studio, workflow automation with n8n
- **Systems:** Rust, Tauri

## Projects

A few things I have built. Open source first, then closed-source products.

### [KEYPro](https://github.com/Pavangokulbr/keypro) · open source

Keep real API keys out of your apps. Your apps hold a revocable fake key that looks like a real provider key. KEYPro checks it, swaps in the real key from a local encrypted vault, forwards the request and logs what happened. Revoke the fake key and that app loses access at once.

- Rust core with an AES-256-GCM envelope-encrypted vault and an OS-keychain master key
- Name-constrained local CA for TLS interception of provider hosts only
- Tauri and React tray app for Windows
- Providers: OpenAI, Anthropic, OpenRouter, Gemini
- Status: alpha. [Architecture](https://github.com/Pavangokulbr/keypro/blob/main/ARCHITECTURE.md) and [security model](https://github.com/Pavangokulbr/keypro/blob/main/SECURITY.md) are in the repo.

### [Atlas](https://github.com/Pavangokulbr/atlas) · open source

Let a coding agent work on a WordPress site without giving it a blind shell. Atlas is a WordPress plugin that exposes one MCP endpoint. Claude Code, Cursor, Codex or any MCP client connects and can run PHP and WP-CLI, edit files, build pages and upload media. Every call is gated, checked, backed up and logged.

- 27 tools in four groups: files, code, knowledge and site, plus Gutenberg and Divi content
- Safety layers: off by default, domain lock, path jail, PHP syntax check first, backup before every write, audit log and a crash-safe sandbox
- Administrators only, each with their own Application Password. No calls to outside servers
- 11 built-in skills, team instructions and a per-site design system give the agent senior-developer judgment
- Status: 0.3, GPL-2.0-or-later. Needs WordPress 6.9+ and PHP 8.1+. Try it on staging first.

**Built with Atlas.** Sites and mobile-optimised WordPress UIs, all editable by the site owner afterwards. Plug and play: upload the plugin, switch it on, connect your agent.

<p>
<img src="https://raw.githubusercontent.com/Pavangokulbr/Pavangokulbr/main/assets/atlas/kashmir-travel.png" alt="Travel site, built with Atlas" width="32%">
<img src="https://raw.githubusercontent.com/Pavangokulbr/Pavangokulbr/main/assets/atlas/digital-art.png" alt="Digital art marketplace, built with Atlas" width="32%">
<img src="https://raw.githubusercontent.com/Pavangokulbr/Pavangokulbr/main/assets/atlas/blue-streetwear.png" alt="Streetwear store, built with Atlas" width="32%">
<img src="https://raw.githubusercontent.com/Pavangokulbr/Pavangokulbr/main/assets/atlas/aethera-ai.png" alt="AI landing page, built with Atlas" width="32%">
<img src="https://raw.githubusercontent.com/Pavangokulbr/Pavangokulbr/main/assets/atlas/clothfits-mobile.png" alt="Mobile-optimised app UI, built with Atlas" width="32%">
<img src="https://raw.githubusercontent.com/Pavangokulbr/Pavangokulbr/main/assets/atlas/fashion-mobile.png" alt="Mobile-optimised app UI, built with Atlas" width="32%">
<img src="https://raw.githubusercontent.com/Pavangokulbr/Pavangokulbr/main/assets/atlas/runova-mobile.png" alt="Mobile-optimised app UI, built with Atlas" width="32%">
</p>

### Closed-source products

<table>
  <tr>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/Pavangokulbr/SAMS">SAMS</a> · closed source</h4>
      <p>Sports Academy Management System. Players, skill assessments, attendance, fees, a shop, staff timesheets and a no-password parent portal in one platform. Source and live links are not public.</p>
      <a href="https://github.com/Pavangokulbr/SAMS"><img src="https://raw.githubusercontent.com/Pavangokulbr/SAMS/main/docs/sams-preview.gif" alt="SAMS preview"></a>
    </td>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/Pavangokulbr/Paisa">Paisa</a> · closed source</h4>
      <p>A private money ledger for Android. It reads the bank alerts already on your phone and writes the ledger for you. No account, no server of its own.</p>
      <a href="https://github.com/Pavangokulbr/Paisa"><img src="https://raw.githubusercontent.com/Pavangokulbr/Paisa/main/docs/paisa-preview.gif" alt="Paisa preview"></a>
    </td>
    <td width="33%" valign="top">
      <h4><a href="https://github.com/Pavangokulbr/Snapout">Snapout</a> · closed source</h4>
      <p>Counts the Reels and Shorts you watch, pauses you every few and blocks the apps you pick. A pause, not a wall. Android, free with an optional Pro tier.</p>
      <a href="https://github.com/Pavangokulbr/Snapout"><img src="https://raw.githubusercontent.com/Pavangokulbr/Snapout/main/docs/snapout-preview.gif" alt="Snapout preview"></a>
    </td>
  </tr>
</table>

### MCA projects

Two design-stage projects from my MCA, each with a PRD, a clickable mockup and a written project report. They are mockups and documentation, not shipped software. Both live in [Pavangokulbr/MCA](https://github.com/Pavangokulbr/MCA).

**[TokenTrail](https://github.com/Pavangokulbr/MCA/tree/main/Project01-TokenTrail):** patients track a clinic queue token on their phone after a QR scan, so they wait nearby instead of in a crowd.

<p>
  <img src="https://raw.githubusercontent.com/Pavangokulbr/MCA/main/Project01-TokenTrail/mockup/screens/P1-LiveStatus.png" width="19%" alt="TokenTrail live status">
  <img src="https://raw.githubusercontent.com/Pavangokulbr/MCA/main/Project01-TokenTrail/mockup/screens/P5-YourTurn.png" width="19%" alt="TokenTrail your turn">
  <img src="https://raw.githubusercontent.com/Pavangokulbr/MCA/main/Project01-TokenTrail/mockup/screens/S2-QueueDesk.png" width="40%" alt="TokenTrail queue desk">
</p>

**[MoodPulse Classroom](https://github.com/Pavangokulbr/MCA/tree/main/Project02-MoodPulse-Classroom):** students scan a fixed desk QR and tap one emoji. Faculty see an anonymous, time-mapped engagement pattern for each lecture.

<p>
  <img src="https://raw.githubusercontent.com/Pavangokulbr/MCA/main/Project02-MoodPulse-Classroom/mockup/screens/M1-PickMood.png" width="19%" alt="MoodPulse pick a mood">
  <img src="https://raw.githubusercontent.com/Pavangokulbr/MCA/main/Project02-MoodPulse-Classroom/mockup/screens/F3-LectureDetail.png" width="40%" alt="MoodPulse lecture detail">
  <img src="https://raw.githubusercontent.com/Pavangokulbr/MCA/main/Project02-MoodPulse-Classroom/mockup/screens/A1-DeptOverview.png" width="40%" alt="MoodPulse department overview">
</p>

## GitHub stats

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=Pavangokulbr&show_icons=true&hide_border=true&count_private=true&theme=default)](https://github.com/Pavangokulbr)
[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Pavangokulbr&layout=compact&hide_border=true&langs_count=6)](https://github.com/Pavangokulbr)

## How I work

- Start from the user's problem, then pick the simplest architecture that solves it.
- Long-running work belongs in background processing, not in a request that waits.
- Validate early. Ship the smallest useful version, then iterate.

## Connect

- LinkedIn: [linkedin.com/in/pavangokul](https://www.linkedin.com/in/pavangokul/)
- GitHub: open an issue or a discussion on any of my repositories.
