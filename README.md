<div align="center">

<img src="assets/OWLLM_Hero.png" alt="OwLLM" width="600" />

# OwLLM · Your whole fleet. One AI team.

**Orchestrated Workflow for Large Language Models**

**Send a message to your companion on Telegram.** Ask it to investigate a camera fault on a Jetson, patch the app and test the change on your other computers.

OwLLM is a free desktop app for Windows, macOS and Linux. Put a local model, a subscription agent and a cloud API on the same project. Give each role the tools it needs.

[**Try the demo**](https://owllm.app/#tour) · [**Download**](#download-owllm) · [**See the trials**](#mcp-trial) · [**★ Star OwLLM**](https://github.com/OwLLM/owllm)

</div>

[![Example Telegram exchange about a camera reconnect bug. The Jetson and MacBook pass. The Windows office PC is offline, so the team holds the rollout. Open the full sample Devices screen.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-fleet-example.png)](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-devices.png)

**How the message reaches the machines.** Link your companion to Telegram and select the project. OwLLM routes the request to its agents. With remote access enabled, they can run commands on paired computers and return the findings to your chat. The example above uses fictional devices.

## Support a customer while they keep working

| What you need | What to ask your team |
| --- | --- |
| [Background work](https://owllm.app/solutions/ai-device-management/) | “Compare the logs on the two inspection PCs. Build the patch on the affected machine and run its test suite.” Shell work on approved devices leaves the keyboard and mouse free. |
| [An app you can only operate on screen](https://owllm.app/solutions/ai-remote-desktop-control/) | “Open the diagnostics panel and capture the error.” Medusa Desk provides screen and input control on an authorized remote desktop. |
| [A machine stuck before login](https://owllm.app/solutions/kvm-ai-agent/) | “Show me the boot screen and check whether the drive appears.” A connected NanoKVM or PiKVM provides the screen and keyboard even before the OS loads. |

[**Open the full fleet screenshot**](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-devices.png) · [**Explore multi-account automation**](#two-accounts-on-the-same-social-network) · [**See the rescue USB**](#take-owllm-into-the-field)

## Download OwLLM

<!-- owllm:downloads -->
<!-- Generated from owllm-desktop/scripts/download-targets.mjs by
     owllm-desktop/scripts/sync-readme-downloads.mjs. Edit that table, not this block. -->

<table align="center">
<tr>
<td align="center">
<a href="https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.exe"><img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/windows-card.svg?v=5" width="200" alt="Download OwLLM for Windows" /></a>
<br />
<sub><b><code>OwLLM.Desktop.Setup.exe</code></b><br />Installer (.exe) · Intel / AMD 64-bit · updates itself</sub>
</td>
<td align="center">
<a href="https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.AppImage"><img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/linux-card.svg?v=5" width="200" alt="Download OwLLM for Linux" /></a>
<br />
<sub><b><code>OwLLM.Desktop.AppImage</code></b><br />AppImage · Intel / AMD 64-bit · updates itself</sub>
</td>
<td align="center">
<a href="https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.dmg"><img src="https://raw.githubusercontent.com/OwLLM/.github/main/profile/macos-card.svg?v=5" width="200" alt="Download OwLLM for macOS" /></a>
<br />
<sub><b><code>OwLLM.Desktop.Setup.dmg</code></b><br />Disk image (.dmg) · Apple Silicon + Intel · updates itself</sub>
</td>
</tr>
</table>

<div align="center">

**Linux on ARM64** — NVIDIA Jetson / Thor, Raspberry Pi, ARM servers: [OwLLM.Desktop.aarch64.AppImage](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.aarch64.AppImage)

</div>

<details>
<summary><b>⬇️ All 9 downloads</b> — every OS, both architectures, <code>.deb</code> / <code>.rpm</code> / portable Windows (6 more than the cards above)</summary>

**Windows**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| Windows 10 / 11 — Intel or AMD 64-bit ⭐ | Installer (.exe) | [OwLLM.Desktop.Setup.exe](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.exe) | yes |
| Windows — portable, no installation | Portable (.exe) | [OwLLM-Desktop-portable-x86_64-pc-windows-msvc.exe](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM-Desktop-portable-x86_64-pc-windows-msvc.exe) | no — reinstall to update |

**macOS**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| macOS — Apple Silicon and Intel ⭐ | Disk image (.dmg) | [OwLLM.Desktop.Setup.dmg](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.Setup.dmg) | yes |

**Linux — Intel / AMD 64-bit**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| Any Linux — Intel or AMD 64-bit ⭐ | AppImage | [OwLLM.Desktop.AppImage](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.AppImage) | yes |
| Ubuntu / Debian — Intel or AMD 64-bit | Package (.deb) | [OwLLM.Desktop.deb](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.deb) | no — reinstall to update |
| Fedora / RHEL / openSUSE — Intel or AMD 64-bit | Package (.rpm) | [OwLLM.Desktop.x86_64.rpm](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.x86_64.rpm) | no — reinstall to update |

**Linux — ARM64**

| Your machine | File | Download | Auto-updates |
| --- | --- | --- | --- |
| Any Linux on ARM64 — NVIDIA Jetson / Thor, Raspberry Pi, ARM servers ⭐ | AppImage | [OwLLM.Desktop.aarch64.AppImage](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.aarch64.AppImage) | yes |
| Ubuntu / Debian on ARM64 | Package (.deb) | [OwLLM.Desktop.arm64.deb](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.arm64.deb) | no — reinstall to update |
| Fedora / RHEL on ARM64 | Package (.rpm) | [OwLLM.Desktop.aarch64.rpm](https://github.com/OwLLM/owllm/releases/latest/download/OwLLM.Desktop.aarch64.rpm) | no — reinstall to update |

⭐ = pick this one if you are unsure. On Linux the **AppImage** is starred because it is the only
Linux package the in-app updater can replace by itself; `.deb` and `.rpm` installs have to be
re-downloaded to update.

</details>

<div align="center">

**Same list as a page:** [DOWNLOAD.md](https://github.com/OwLLM/owllm/blob/main/DOWNLOAD.md) · [Linux install guide](https://github.com/OwLLM/owllm/blob/main/INSTALL_LINUX.md) · [release notes and checksums](https://github.com/OwLLM/owllm/releases/latest)

Every link above is permanent — it resolves to the newest release at the moment you click it, so it never needs updating when a release ships.

</div>

<!-- /owllm:downloads -->

## We build OwLLM with OwLLM

One agent works on the interface while another works on the backend in a separate Git worktree. They share project rules and decisions through Team Memory. Review the diffs, merge the changes and check the result before release.

![Example project. The orchestrator sets phone and desktop requirements. The coder uses a paired desktop model, applies the fix and runs tests on the laptop. The critic reviews both layouts and the test results.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-coding-example.png)

**Pick where the work runs.** A laptop can keep the repository and run tests while a paired GPU desktop handles inference. The model receives the context you send. You can also build and test directly on a paired target with the right toolchain.

### Go from a selected control to a tested change

![GUI Builder sample form with Save profile selected and its properties ready to edit.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-gui-builder.png)

**Point to the button.** In this GUI Builder example, select **Save profile**, ask for a wider button and bind the click to an action. Try the form, adjust the spacing yourself and save the control to your library.

**Review the change.** Inspect the diff, check phone and desktop layouts in the shared browser and run your project’s tests. The Verification Gate reads the command’s exit status. You decide whether to ship.

[![OwLLM Coding workspace with project navigation, agent conversation and project actions](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-coding.png)](https://owllm.app/solutions/ai-coding-agent/)

| [Design the team](https://owllm.app/solutions/multi-agent-ai-platform/) | [Choose a model that fits](https://owllm.app/solutions/local-llm-app/) |
| --- | --- |
| [![Team Studio showing Code Operator, Research Lab and Chief of Staff](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-team-studio.png)](https://owllm.app/solutions/multi-agent-ai-platform/) | [![Model Workshop showing hardware fit ratings for local models](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-model-workshop.png)](https://owllm.app/solutions/local-llm-app/) |
| Pick a workflow, then change the roles, handoffs, skills and tools. Start with one agent or put a second model in charge of review. | Check GPU and system memory estimates before downloading a GGUF. Prepare datasets, fine-tune supported models and export your own quantized builds. |

<details>
<summary><b>Where your code goes and how to connect a second machine</b></summary>

Network serving is opt-in. Use the server key and a trusted LAN or secure tunnel for the HTTP connection. Check the isolation indicator before granting tool access. Windows supports WSL2, with Lima on macOS and bubblewrap on Linux in beta. Cloud providers and connected tools receive the data you send them.

[Set up a local model](https://owllm.app/how-to-use/) · [Explore project isolation](https://owllm.app/solutions/ai-agent-sandbox/) · [Read the agent design notes](docs/AGENTIC_DESIGN.md)

</details>

<a id="mcp-trial"></a>

## In development · Two ways to give a model less to read

### Let code handle repeated tool calls

We asked Gemma 4 E4B to find the longest of 12 synthetic files by line count. With direct reads it took 13 model rounds and 181,900 input tokens. With a script it took 2 rounds and 20,082 input tokens, **89% fewer across the whole task**.

![Code-driven file scan. Direct reads used 181,900 prompt tokens over 13 rounds. A JavaScript loop used 20,082 over 2 rounds, saving 89% across the task.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-scan-example.png)

**Why it worked.** Each direct call put another file in the conversation. On the next round the model received the earlier files and the tool list again. A prompt hint led Gemma to write one JavaScript loop. OwLLM’s `run_code` sandbox called `read_file` 12 times, counted lines and returned the result. That kept the intermediate text out of the model’s context.

**Where MCP fits.** Model Context Protocol (MCP) connects the tools. Code decides how to combine their results. OwLLM checks each call and only lets scripts use permitted connected tools marked read-only by their server. Writes still require direct calls. The file trial used a built-in tool with connected MCP servers disabled.

### Find MCP tools when you need them

![MCP discovery reduced the first prompt by 40.1%, from 15,882 to 9,520 tokens. Mean model rounds increased from 1.1 to 2.4.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-discovery-example.png)

In a separate test, we gave Gemma the names of six MCP servers alongside OwLLM’s built-in tools. For a request like “Show my Git status”, it could search for a matching tool, read the required arguments and call `git_status` with the repo path. Deferring the 36 connected definitions saved **40.1% on the first prompt**. Searching added model rounds. The replies were simulated, so we measured tool selection and required arguments.

| Tool discovery | Full list | On demand |
| --- | ---: | ---: |
| Mean first-request prompt tokens | 15,882 | **9,520** |
| Attempts with the expected valid tool call | 14/16 | **16/16** |
| Mean model rounds | 1.1 | 2.4 |

> **Development preview · 16 December 2026.** Both options were off by default in the test build. These figures describe one local model and two specific tests. They do not predict time or cost savings for other workloads.

<details>
<summary><b>How we tested and what the numbers mean</b></summary>

- **Setup.** Gemma 4 E4B Q5_K_M on llama-server b13265 at temperature zero. The server counted prompt tokens, excluding generated output.
- **File scan.** Twelve synthetic Markdown files, connected servers disabled. With the script tool alone the model never wrote a script. The prompt hint mattered. The sandbox limits scripts to 60 seconds, 64 MB of heap and 50 calls to permitted read-only tools.
- **Discovery.** Eight tasks, two attempts per mode per task. The definitions were real. The harness checked the requested server, tool and required arguments, then simulated the reply. It did not execute the external services.
- **Release checks.** The development build passed 423 of 423 automated checks, including sandbox cancellation, runaway recursion and memory limits. This was a separate check of the build, independent of the model trial.

[Download the aggregate results as JSON](assets/mcp-trial.json)

</details>

## Two accounts on the same social network

Give **Studio** the product launch and **Field notes** the site visit report. Each LinkedIn account has a separate browser session, calendar and instructions. Set one to prepare drafts for review and authorize publishing separately on a connected channel.

![Schedule preview with two LinkedIn accounts. Field notes has its own calendar with Prepare a draft selected.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-social-schedule.png)

**Watch a real scheduled run.** On a Jetson Orin NX, OwLLM used Gemma on a paired notebook to prepare a LinkedIn post. The first scheduled review failed. A tighter brief limited the post to approved facts and 50 words. The next run delivered a 33-word draft. Nothing was posted.

[Watch from 6:52](https://owllm.app/recordings/social/session.mp4#t=412) · [Read the recorded run details](https://owllm.app/recordings/social/evidence.json)

## Take OwLLM into the field

**Working Windows PC** · [OwLLM Go](https://owllm.app/solutions/portable-ai-usb/) keeps your models, settings and app history on a USB drive. Bring a local model to a trusted site PC and work offline. Windows and other tools can still keep local records.

**PC won’t boot** · Nightwatch is a separate **prototype** for x64 UEFI machines. Start Windows PE for startup and system file repair or Linux SystemRescue for drive inspection and file recovery. You decide when repair starts.

![Nightwatch prototype menu rendering from the boot theme. Choose Windows Rescue, Linux Rescue or the internal drive.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-nightwatch.png)

*Boot menu rendering from the Nightwatch theme. The optional Rescue Link reports a read-only drive inventory to a designated OwLLM computer.*

## From release notes to a launch campaign

![The researcher checks release notes, the writer prepares LinkedIn and Telegram drafts and the assistant schedules a review. Nothing is sent.](https://raw.githubusercontent.com/OwLLM/.github/main/profile/screenshots/owllm-social-example.png)

**Keep the brief between sessions.** Save your editorial rules in the project, keep source links in the Notebook and let Team Memory carry decisions into the next review.

### More projects to try

| Start with | What you can do |
| --- | --- |
| [A supplier portal](https://owllm.app/solutions/ai-browser-automation/) | “Every morning, open the order page, compare promised dates with the project plan and list the parts that will arrive late.” Step into the shared browser when a site needs you. |
| [A mechanical assembly](https://owllm.app/solutions/digital-twin-3d-cad/) | Import an assembly into Digital Twin, select a part in the 3D view, mate its faces and inspect actuator motion. |
| [A week of social posts](https://owllm.app/solutions/ai-social-media-manager/) | Plan content by account, organize the calendar and review drafts before publishing. |
| [A recurring task](https://owllm.app/solutions/ai-task-scheduler/) | Put a brief on the schedule, send it to an agent and inspect the run history. |
| [A second machine](https://owllm.app/solutions/ai-device-management/) | Pair a computer you control, inspect its screen and send work to the machine with the right tools. |
| [A model of your own](https://owllm.app/solutions/fine-tune-llm-locally/) | Build a dataset, train an adapter and try the resulting model in a project. Hardware and format support vary. |
| [A voice conversation](https://owllm.app/solutions/ai-chatbot-telegram-whatsapp/) | Choose an animated desktop companion, its voice and model. Connect the messaging bridges you use. |

## Try it, then show us what worked

1. [Explore the guided demo](https://owllm.app/#tour) with sample data, or [install OwLLM](#download-owllm) and choose the modules you need.
2. Give an agent a small task with a visible result. Try “Find the test for this function and explain what it checks.”
3. **Useful to you? Click ★ Star at the top of this repo** to save it in your GitHub stars. [Share a workflow in Discussions](https://github.com/OwLLM/owllm/discussions) so someone else can try it.

[Report a bug](https://github.com/OwLLM/owllm/issues) · [Contribute a team or translation](CONTRIBUTING.md) · [Release history](https://github.com/OwLLM/owllm/releases) · [Security](SECURITY.md)

## ✨ Recent highlights

- **1.2.7 — Sync without repeated downloads, and a ready-made support project for each customer.** A crash can no longer leave account sync downloading your whole history again and again. The account window now shows what went wrong when sync has a problem. Create a companion without choosing a project, and OwLLM makes a tech-support project for that customer, with its own rules and a support skill.
- **1.2.6 — Give each customer companion its own project.** Open **Project settings → Companion** to choose its model, devices, permissions and invitations in one place. Customers can send a service request with `/request`; you approve or decline it, and the approved work runs even with the project closed. Reports stay private until you choose **Send to customer**.
- **1.2.5 — Keep your browser tabs together by project.** On Windows and Mac, switch projects from a single list, find recent pages beside your shortcuts and zoom with Ctrl + scroll. Closing the last tab keeps you in the same project. In chat, see which microphone is listening and check the sound level. To connect [OwLLM Remote](https://owllm.app/download/#mobile), choose **Devices → Pair a phone**.

- **1.2.3 — Your PC in your pocket, from anywhere.** The Android app **OwLLM Remote 1.1.0** reaches your PC on any network after one scan, with no VPN, account or open router port. Talk to your companion, send and receive photos, documents and voice messages, and see each device's specs. Give a customer an invitation, and their phone sees only their own companion and machines. [Get the phone app](https://owllm.app/download/#mobile).
- **1.2.1 — Play a treasure hunt, lend an API subscription, attach any file.** Gamify opens on **The Three Legends**, an adventure with six heroes, quests, puzzles and bosses. **Subscription Sharing** lets you lend an API subscription to another person with limits and an end date, while your key stays on your PC. Attach files of any type and size. The Notebook Digest keeps small requests short and never loses your notes. New work always starts in a project tab, projects on exFAT and FAT32 drives run, and Devices lists online machines first.
- **1.2.0 — See your team at work, run schedules silently.** The new **Hybrid view** gives the agents at work large chat cards while the others wait below. **Run silently** keeps scheduled jobs from switching your page or opening windows in front of you. Every agent has a new character, **Robots or Owls**. The chat pins the active goal and shows skills, date and duration for each run. Copy memory between projects, and API keys are now encrypted on disk.
- **1.1.9 — One workspace, a new look, automatic Sync.** Agents and Coding now share one workspace: Solo or Team, Chat or Graph, from the same header. A clean run merges and syncs without pressing a button, including the second agent's work. New **Pocket Foundry** team portraits and icons, a composer that always shows who gets your message, editable Quick run rules, and full context for Qwen4 mixture-of-experts models.
- **1.1.7 — GUI Master and Flight Path.** Select a control and ask GUI Master to change it. Watch the preview refresh, sketch artwork in AI Drawing and bring a saved component into your project. In Agents, replay a run and inspect each recorded handoff on the editable graph.
- **1.1.6 — GUI Builder on real projects, Qwen4 that fits:** the builder previews a project's real React screens (missing preview tools installed with one click, Vite settings handled), and the item you pick is shared with the project's agent so you can just say "make this wider". Qwen4 mixture-of-experts models keep their experts in system RAM and their lookup tables on disk, so bigger models run on smaller GPUs. Engines no longer ask to update after a brief GPU detection hiccup.
- **1.1.5 — GUI Builder grows up:** the builder opens in its own window from a new header button, opens straight into the project you are working on, and keeps a personal **component library** you can reuse across projects. A new **Design Mode** lets you pick any control or container on screen and restyle it visually. Newest models (GPT-6.3 Astra, Gemini 4 Carbon/Neon/Hydrogen, Mistral Large 4), correct plan-usage bars, page translation and script pop-ups in the in-app browser, and smarter local-model downloads.

<details>
<summary><b>Full changelog (0.6.37 → 1.2.7)</b></summary>

| Version | Highlight |
|---|---|
| **1.2.7** | Account sync no longer repeats the full download after a crash · sync problems shown in the account window · a tech-support project made for each new companion · machine cards with country and online status |
| **1.2.6** | Customer companions set up inside their project · one model for desktop, phone and linked chats · customer service requests with your approval · private reports and Support replies · machines grouped by type |
| **1.2.5** | Larger browser controls and separate project tabs on Windows and Mac · microphone selector and level meter · one-click phone pairing · safer login editing · automatic cleanup of old build files |
| **1.2.4** | **Windows catches up with 1.2.3**: phone from anywhere, files and voice both ways, Devices page · all local engines updated to **llama.cpp b13800** |
| **1.2.3** | **OwLLM Remote 1.1.0 for Android works from anywhere**, encrypted from phone to PC · photos, documents and voice messages both ways · Devices page with specs, screens open in Medusa Desk · customer invitations valid seven days · full chat toggle and Stop on each working agent card |
| **1.2.1** | Playable **treasure hunt**, The Three Legends · **Subscription Sharing** for API subscriptions, with invitation, limits and end date · attach files of any type and size · Notebook Digest keeps small requests short, with edit, merge, drop and stop · one way to open a project · projects on exFAT and FAT32 drives · online devices first · Mac companion placement with two displays · no Notebook card stuck on Running after a crash · new Home icons |
| **1.2.0** | **Hybrid view** between Chat and Graph · **Run silently** for scheduled agent tasks, on by default · agent characters in two sets, **Robots or Owls** · chat layout with pinned goal, skills per run, full date, time and duration · live Team dashboard with searchable history · copy memory between projects · Social Media Team for existing projects · API keys encrypted on disk · Claude Opus 5.6, Sonnet 5.6, Kimi K3.2 Flash and more models · confirmation before closing a page · new icons and Rules tab |
| **1.1.9** | **Agents and Coding in one workspace** · **automatic Sync** after a clean run, second agent included · **Pocket Foundry** portraits and icons (original owls still in the picker) · message recipient shown in the composer, chosen from its **To** menu · redesigned crew window (Agents, Connections, Skills) · editable Quick run rules · Qwen4 MoE context sized with system RAM · fix for the in-app browser crash on `file:` and `data:` pages · GUI Builder handles Vite asset imports |
| **1.1.8** | Windows automatic updates wait up to 60 seconds for temporary file locks to clear before checking for a running app |
| **1.1.7** | GUI Master remembers each project and works across Live GUI, Components, AI Drawing and My Library · Flight Path combines replay and editing for Solo and Team · file attachments in Companion and GUI Master · improved previews for large documents |
| **1.1.6** | GUI Builder previews real project screens: one-click preview tools, Vite settings, test files hidden · **picked item is shared with the project agent** · Qwen4 MoE experts in RAM, PLE lookup tables recognised and sized correctly · no false engine update after a GPU probe hiccup · handoffs wait for a model and keep a history · Usage panel follows the selected provider |
| **1.1.5** | **GUI Builder in its own window** + header button, opens in the current project · **My library** of reusable components · **Design Mode**: select and restyle any control · agent skill for GUI components with the whole design in view · **GPT-6.3 Astra, Gemini 4 Carbon/Neon/Hydrogen, Mistral Large 4** and more; retired models removed · Usage panel: shared quota reads, no false 100%, follows the selected provider · in-app browser: page translation, script-filled pop-ups, site search tool for agents · Hugging Face search filters combine (AND), shared n-gram tables download correctly · K-Dense, Hugging Face and Vercel skill sources, extra skills download on demand · handoffs wait for a model and keep a history |
| **1.1.3** | Lower memory use: saved tabs load when first used, hidden tabs sleep, WSL file cache is released. Crash repairs: stuck graphics process, black companion background, leftover agents. One message starts one agent. Saying "deploy it" no longer starts an app release. Devices: Hide and Delete. Project handoffs wait for the target's model choices. |
| **1.0.87** | Devices: fewer duplicate controls, persistent agent panel, Screen and input page with resizable viewers. Models: usage filters, per-tab sorting, Hugging Face provenance/files/evaluations, update status and independent details scrolling. PDF attachment timeouts and app password-autofill safeguards. |
| **1.0.62** | **Solo agents as fast as the Code page** — reused workspace per page, capped resumed session, quick runs skip the full verify · **CLIs update themselves when new models arrive** + ⬆ Update all CLIs · **Claude Opus 5.5, GPT-6 Sol/Luna, Grok 4.7** · Notebook judge reads narrated verdicts · two Agents pages on one project run independently |
| **1.0.61** | Agentic teams finish the job — completion loop, coverage-based done, team publish, Project-Card mode · Stop targets the run · idle app no longer boots WSL every heartbeat |
| **1.0.43** | **Digital Twin project assets (`.owdt`) + hierarchical assembly import/link** · merged parts select as one atomic unit · canvas ↔ parts-list selection sync · actuator overview infographic · natural TTS voices + a global Stop · dictation inserts at the caret · macOS WebKit history bounded |
| **1.0.38** | Code page saves past **4 MB** (hot-blob ceiling) · pushes unblocked (115 MB publisher backup dropped + guard) · squash integration stops manufacturing dead-end conflicts · **global undo/redo** · Digital Twin actuators + a real Step 3 run |
| **1.0.37** | A blocked run **auto-Syncs** — the conflict is handed to the agent, never a dead end · Digital Twin **Merge view**: parts cement into one unit |
| **1.0.36** | Digital Twin **Mate view** — face-level mating + actuator mates for automation/robotics |
| **1.0.35** | **Kill the git storm** — one bounded origin probe per session · world chat: replying to a request accepts it, real messenger UI · refreshed provider catalogues |
| **1.0.33** | Project-scoped rule-set profiles · every provider split into **Subscription** and **API** pages · one device row per machine (deleting one sticks) |
| **1.0.31** | Page worktrees protected across Windows and WSL · the janitor's quarantine no longer blocks page runs |
| **1.0.0 → 1.0.30** | The 1.0 line: **global disk janitor** (every producer has a registered cleaner, host memory bounded too) · **background work survives the turn** — orphan watch + auto-resume on every CLI and OS · Windows PTY login fixed · a dead renderer no longer blacks out an agent-browser tab · skills picker v2 · a promoted release is noticed in minutes |
| **0.9.42** | Agent runs require isolated worktrees (no silent shared-folder fallback) · honor inherited agent model settings |
| **0.9.40** | Account-ownership guard quarantines transplanted `.owllm` credentials · `/dl` resolves per-OS to the newest build · World Map Solar-System explorer |
| **0.9.39** | macOS auto-updates fixed — signed app bundle preserved after launch |
| **0.9.36** | Notebook working-notes auto-clear · dedicated "Finish onboarding" settings row |
| **0.9.32** | World-Map persistence client · fixed additive presence counts (stable-id clients only) |
| **0.9.29** | Onboarding account setup · GitHub repo-picker import · notebook window-lease + cross-PC sync |
| **0.9.27** | Signing popup · real-clock globe lighting · **marketplace in Settings** |
| **0.9.26** | **Cross-PC sync coordinator** — one transaction replaces FF-only Merge/Push dead-ends · creator self-service · guided onboarding |
| **0.9.14** | **World Map** + private-fleet modes |
| **0.9.5** | Recover missing vault clones on startup |
| **0.9.3** | Recover projects, settings, notebooks, model picks & Code chats across WebView profile changes |
| **0.9.2** | **SQLite mirror of durable localStorage** — history survives WebView profile changes · Tao keyboard-deadlock patch |
| **0.8.99** | Reliable Linux device login · recover chats after updater profile migration |
| **0.8.96** | Fix app-wide WebView freezes · isolate side-by-side builds |
| **0.8.87** | Linux aarch64 GUI frame fix · AppImage auto-update (Jetson unified VRAM in header) |
| **0.8.86** | Per-install update path — deb/rpm gets Download, not a failing Install |
| **0.8.80** | Prevent WSL disk inflation safely — auto-trim + sparse opt-in |
| **0.8.58** | **Launch OwLLM at login** (per-user, opt-out) · stop the model server before applying an update |
| **0.8.54** | **xAI Grok Build CLI** auto-installs on Windows |
| **0.8.53** | Remote Devices — auto-enable inbound listener for same-account machines |
| **0.8.50** | Images everywhere + click-to-zoom · CSV password import (Chrome 127+ App-Bound Encryption) · size local context from real GGUF KV geometry |
| **0.8.49** | Embedded **P2P device transport (iroh)** — zero-setup off-LAN control · current-device ground truth in every prompt |
| **0.8.48** | Event-loop-free Win32 geometry sync — stop the overlay UI-thread deadlock |
| **0.8.47** | **Credential hub** — live readiness probes, in-app portals, web logins · agent browser gets the OwLLM chrome bar |
| **0.8.43** | **Signed releases across all platforms** — code-signing cert vault · Apple `.cer`+CSR in-app · Jetson CUDA + ARM64 modules · resume interrupted downloads |
| **0.8.40** | Remote-devices pairing fix — real endpoints published at launch, self-healing Pair |
| **0.8.39** | Subscription-CLI agents (Claude Code / Codex) can drive **paired devices** |
| **0.8.38** | **Interactive remote shell** (SSH-like) + agent access to paired devices |
| **0.8.36** | Remote-devices **WAN control** — overlay / public / relay, not LAN-only |
| **0.8.35** | **Remote Devices / Fleet Control** — LAN-direct transport, discovery, approved-dangerous ops · Linux `/dl` links + stable-named assets |
| **0.8.34** | Rule-based publish works for **any** repo · create the GitHub repo for the user in onboarding |
| **0.8.33** | Two-agent Code-page chat — selectable last-reply auto-feed both ways |
| **0.8.32** | Expose **`kvm_node`** to every agent path · settable publish target repo · notebook LogBox + adaptive Kanban |
| **0.8.23** | Notebook plan becomes a **Now / Next / Later Kanban board** |
| **0.8.22** | Notebook redesign — one working-notes box, Digest reads notes/plan/steps |
| **0.8.15** | **Memory Curator context packs** — retrieved memory is reference-only, current-task dominated |
| **0.8.10** | Code-page publish cards in the file-tree rail (commit / merge / push / publish, rule-based) |
| **0.8.9** | Notebook redesign · **media asset library** · **issue tracker** |
| **0.8.6** | llama.cpp **auto parallel slots + continuous batching** for concurrent local agents |
| **0.8.1** | Kimi balance + meaningful usage notes for all providers |
| **0.7.92** | Production **smoke matrix** — the ship/no-ship gate |
| **0.7.88** | Fix Claude on the Code page ("command line too long", `.cmd` shim ~8 KB) · `--prerelease` publish channel |
| **0.7.79** | Auto-`/login` on Connect for REPL CLIs · Kimi K2.7 in the catalogue |
| **0.7.78** | Kimi CLI works inside the WSL sandbox — installed in the seal, login detected, real disconnect |
| **0.7.77** | Browser gateway reaches Gemini & Kimi CLI agents · Kimi subscription detected after login |
| **0.7.76** | OpenAI API-key agents get the full tool loop — browser + files, model-agnostic |
| **0.7.74** | Non-Claude CLIs call `mcp__owllm__browser_*` directly (no ToolSearch) — fixes “0 browser tools” |
| **0.7.72** | Codex / OpenAI CLI agents reach the in-app browser gateway |
| **0.7.70** | Visual New-Project onboarding — pick what you're building, get the right team + sandbox |
| **0.7.69** | The Browser Agent runs host-side even inside a sealed team (its sandbox exception) |
| **0.7.66** | The **Browser Agent** — a team role that owns localhost & the web; its card is the browser remote |
| **0.7.62** | Fix: a space in the config path silently starved CLI browser tools (short-path) |
| **0.7.60** | CLI agents get the browser under the correct `mcp__owllm__` tool names |
| **0.7.58** | Solo-loop graph fixed — Coder + Critic share a row, Publisher below; positions remembered per mode |
| **0.7.53** | **Native Agent Browser** — the app's own engine (no Python/Chromium) · password vault + import (Chrome/Edge/Brave/Opera) · mobile emulation · localhost |
| **0.7.52** | Cross-platform + unified-memory readiness — Metal/Linux engines packaged; Apple/AMD/NVIDIA shared-RAM budgets |
| **0.7.49** | Model-agnostic account-usage meters (every provider) |
| **0.7.48** | Code-page right column — project rules + Run Notebook, wired into the solo coder |
| **0.7.46** | URL-in-goal preflight fix (websites are fetched, never mistaken for files) · Notebook shows the digest agent's model |
| **0.7.45** | Mid-run steering that actually lands (injected between tool calls on local models) + the 📓 Run Notebook with Digest agent + auto-feed |
| **0.7.44** | Multiple Agents pages — tab strip, parallel teams on same/different projects, runs survive tab switches |
| **0.7.37** | Team Memory rebuilt — FACTS vs worklog split, vault quarantine, BM25-lite retrieval, redesigned viewer + graph |
| **0.7.36** | Solo-Loop v2 — canvas-title switch, lean Coder → Critic → Publisher loop, code-signing config on the Publisher card |
| **0.7.33** | EV code-signing for the app binary AND installer (one identity, SmartScreen reputation) |
| **0.7.32** | Catch-up Latest — Browser Control v1 (persistent logged-in browser the model drives) + out-of-project file auto-ingest |
| **0.7.25–.26** | Deterministic preflight — unreadable out-of-project brief stops the run in seconds with the exact fix; readable files auto-copied in |
| **0.7.23** | Agent editor ✨ Organize — split a freeform prompt into Mission / Rules / Definition of Done |
| **0.7.13** | Editable file viewer + verifiable skill sync |
| **0.7.4** | 📇 Project Card editor in ⚙ Project settings — goal, verify, release config, Steward lint inline |
| **0.6.87** | Cross-provider skill self-load — agents on Claude/Codex/Gemini/local pull any skill by reading `.owllm/skills/<id>` with their native file tool |
| **0.6.86** | Auto-install the full skill library on first run (background, idempotent) — no manual Skill Library dialog |
| **0.6.85** | Skill badges — every agent card shows a ribbon of its equipped-skill icons (hover for names); capability is finally visible, not hidden in config |
| **0.6.84** | Fixed: TS-only builds shipped stale UI (now forced fresh embed) · team choice persists across restart · “shipped” ≠ committed honesty rule |
| **0.6.83** | Inline agent-card editor — click a card to edit that agent’s model, colour, and prompt (shipped in 0.6.84) |
| **0.6.82** | Verification gate works out-of-the-box — auto-detects a check (npm/cargo/pytest/go) + a Verify-command field in project settings |
| **0.6.81** | OWLLM Team — one adaptive build team (right-size activation + contract-lock before cross-lane fan-out) replacing five fixed coding teams · "Save as new…" team fork |
| **0.6.80** | Per-agent verify-fix loop — each coder edits→verifies→fixes against the real check; "done" is a passing build, not a self-report |
| **0.6.79** | The Verification Gate — a first-class, unit-tested check that decides "done" from a real exit code (`.owllm/verify.json`); honest "unverified" when none configured |
| **0.6.78** | Ground the loop in execution — real verify gate + bias-to-action + no self-conditioning (evidence-driven redesign) |
| **0.6.77** | Protect Code-page worktrees from the team sweep (no unmerged-work loss) + separate branch namespaces |
| **0.6.76** | Stop fleet worktrees piling up — no worktree for sequential runs + sweep crashed-run orphans |
| **0.6.75** | "Reset team to template" — pull template fixes (e.g. the publisher rename) onto an existing project's frozen roster |
| **0.6.74** | Publisher agent named as such; Info page cards flow at natural heights |
| **0.6.73** | The team ships its own releases — a Publisher role + host-side build/sign/publish/verify pipeline |
| **0.6.72** | Team-memory graph renders — visible connection lines + always-on node labels |
| **0.6.71** | Team memory becomes work-state sync — agents auto-record what they did and read teammates' relevant work; image-save (9P) fix |
| **0.6.70** | Studio agents — built-in roles in their own column, custom agents deduped by name |
| **0.6.69** | Restore the lean, flexible orchestrator — slim the prompt scaffolding that was compensating for the (now-fixed) dispatch bug |
| **0.6.68** | Fix teams unable to deliver — multi-line dispatch instructions were truncated to a header; honest "not done" report |
| **0.6.67** | Objective eval harness for teams — control-flow tests (all teams) + live-run scorecard + in-app Run Report |
| **0.6.66** | A routing test that judges every team — found & fixed 2 task-classification bugs |
| **0.6.65** | Harness-level run control — structured critic verdict · done-gate · oscillation break · routing parity |
| **0.6.64** | Deterministic routing in the harness — code tasks reach a coder, never the design leader |
| **0.6.63** | Tool results stop falsely showing "Failed" (use the real error flag, not word-matching) |
| **0.6.62** | Fix "smart model acting dumb" (system prompt was demoted to user text) + 20–30 s typing lag |
| **0.6.61** | "Stay in your lane" — layer ownership made universal across every team |
| **0.6.60** | Orchestrator right-sizes the round + strict front-end/back-end ownership |
| **0.6.59** | Product Studio fast-path — fix/ship an existing app without the design phase |
| **0.6.58** | Teams DELIVER — action-forcing orchestrator + operating contract |
| **0.6.57** | Land the team's in-repo work (dedupe agents, image-save diagnostics, WSL inbox retry) |
| **0.6.56** | Finish the orchestrator-crash fix for the Codex agent path (all CLI paths overflow-safe) |
| **0.6.55** | Fix orchestrator "crash after a few seconds" — system prompt overflowed the command line (os 206) |
| **0.6.54** | Team agents honor the auto-approve toggle (can write) · fix image-paste "Access is denied" |
| **0.6.53** | Team memory on every model path ([REMEMBER] writes + injected snapshot) · fixed runaway-CPU freeze |
| **0.6.52** | Server page shows the running model + live context · fixed diagram ring distances |
| **0.6.51** | Scoped Ctrl+A in chats · live tok/s in the header · no doubled orchestrator |
| **0.6.50** | Effect-based abliteration — causal selection + refusal benchmark |
| **0.6.49** | Context capped to fit VRAM (stops CPU spill) |
| **0.6.48** | Auto-context sized from free VRAM after the model weights |
| **0.6.47** | Time-bounded WSL warm-up — no post-reboot hang |
| **0.6.46** | Direct-drive file tools + run timers + 529 retry |
| **0.6.45** | WSL pre-flight folder-reachability check |
| **0.6.44** | Agents told their project root explicitly |
| **0.6.43** | 3D memory graph + sandbox-credential 401 fix |
| **0.6.42** | Curated skill packs, auto-equipped by role |
| **0.6.41** | Project rules sync across PCs |
| **0.6.40** | Full Agent Team Rules + operating contract |
| **0.6.39** | Native best-practice rule set |
| **0.6.38** | Team-memory viewer + cross-PC sync |
| **0.6.37** | Per-agent memory + shared RAG team memory |

</details>

## License

OWLLM, this repository's first-party contents, and the application binaries are
proprietary software owned by **Far island Corporation Ltd.** Official
unmodified executables may be used free of charge; no right is granted to copy,
modify, redistribute, sublicense, or sell repository contents or binaries.

See [LICENSE](LICENSE) and the application [EULA](EULA.md) for the complete
terms. Source for the application itself is not public.

OwLLM stands for **Orchestrated Workflow for Large Language Models**. Thanks to the developers of [llama.cpp](https://github.com/ggml-org/llama.cpp), [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [Tauri](https://tauri.app/), [Unsloth](https://github.com/unslothai/unsloth), [MCP](https://modelcontextprotocol.io/) and the open-weight models that make local inference possible.
