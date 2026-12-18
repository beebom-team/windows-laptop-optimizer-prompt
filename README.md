# Windows Laptop Optimizer Prompt

**[हिंदी में पढ़ें](README.hi.md)**

A copy-paste prompt that turns any AI assistant (Claude, ChatGPT, Gemini, Copilot and others) into a careful technician for your Windows 10 or 11 laptop. It works on any brand (HP, Dell, Lenovo, ASUS, Acer, MSI, Samsung, Surface and more), from budget laptops with 4–8 GB of RAM to gaming laptops and Snapdragon (Arm) laptops. Desktops work too.

The AI **checks the laptop's health and measures it first**: boot time, idle CPU and memory use, the apps that start with Windows, a CPU speed and heat test, free space, and battery wear. It reads your settings and installed apps, and works out what is actually slowing *your* laptop down. Then it shows you a plan with the reason for each item and **changes nothing until you approve**. It makes a **restore point** first, applies changes in stages, **re-checks after each stage**, and ends with a **before/after report** with measured numbers.

**Only safe changes.** No registry hacks, no "debloat" scripts from the internet, no turning off security or Windows Update, no BIOS changes, and nothing that can't be undone.

➡️ **The prompt is in [PROMPT.md](PROMPT.md).**

> ⚠️ Copy the prompt only from this page (github.com/beebom-team/windows-laptop-optimizer-prompt). Don't use copies forwarded on WhatsApp, Telegram or other sites. A changed prompt could make the AI change the wrong things.

> 🧪 **New:** this prompt has not been tested on many laptops yet. If you try it, please [report your laptop](#report-your-laptop) so we can add real results here.

### What's new
- **18 Dec 2026:** first release. Every measurement command in the prompt was run on a real Windows 11 laptop before release.

## Quick start

1. Plug the laptop into its charger, and save and close your open work ([Step 1](#step-1-plug-in-and-back-up)).
2. Make a new empty folder, for example `Documents\laptop-tune` ([Step 2](#step-2-make-a-folder)).
3. Copy the prompt from [PROMPT.md](PROMPT.md) into your AI and send it ([Step 3](#step-3-give-the-prompt-to-your-ai)).
4. Answer its few questions, and click **Yes** on Windows' admin prompt only after reading what will run ([Step 4](#step-4-the-admin-prompt)).
5. Read the plan and reply `go` (or pick items) ([Step 5](#step-5-review-the-plan)).
6. At the end, restart twice and read `report.md` ([Step 8](#step-8-restart-twice-and-read-your-report)).

## Works with your laptop

| Your laptop | What the AI focuses on |
|---|---|
| **Budget laptops** (4–8 GB RAM, Celeron, Pentium, Athlon, Core i3, eMMC or hard disk) | Apps that start with Windows, browser memory, free space, visual effects, and stating plainly where the hardware is the limit |
| **Everyday and business laptops** (Core i5/i7, Ryzen 5/7, Core Ultra) | Start-up apps, pre-installed trials and promotions, power mode, storage, updates, clutter |
| **Gaming laptops** (ASUS ROG/TUF, Lenovo Legion, HP OMEN/Victus, Dell G/Alienware, Acer Nitro/Predator, MSI) | The maker's performance and GPU modes, the screen's refresh rate, games using the big GPU, Game Mode, background recording, heat test |
| **Snapdragon (Arm) laptops** | Apps running in emulation (they use more battery), plus everything above |
| **Windows 10** | Everything above, plus a clear note on security updates (the free ESU runs to October 2027 for enrolled PCs) |
| **Work or school laptops** | Measures and gives advice only; changes nothing (your IT team manages it) |

**It never tells you to buy something.** No "add more RAM", no "get an SSD", no "buy a new laptop", no paid cleaners. Every suggestion uses the laptop you already have. If the hardware is the limit (for example 8 GB of RAM that is always full), the report says so as a plain fact with your numbers.

## What it does

1. **Health check**: free space, Windows Update and support status, Microsoft Defender, disk health and wear, battery health, crashes and device errors, activation.
2. **Measures before**: Windows' own boot-time log (and which apps Windows says slowed start-up), 60 seconds of idle CPU, memory and disk use, the apps using the most memory and CPU, every app that starts with Windows, a CPU test with a 60-second heat test, and storage use.
3. **Reads your settings**: power mode, screen refresh rate, graphics and gaming settings, Storage Sense, drive optimization, tips and ads settings, installed apps, browser extensions, and your laptop maker's app.
4. **Shows a plan**: numbered items, each with the current value, the proposed value, the reason from your numbers, the risk, who does it (the AI or you), and how to undo it.
5. **Applies only what you approve**, after a restore point, in stages, re-checking after each one and undoing anything that made things worse.
6. **Measures after** the same way, and writes a before/after report.

It also gives you **free advice for things only you can do**: your browser's memory-saving settings, the maker's performance and battery-limit modes, cleaning vents from outside, restarting weekly, and which of your own files take the most space.

## What it changes (only with your approval)

| Area | Examples |
|---|---|
| **Start-up** | Turns off apps that don't need to start with Windows (game launchers, chat apps, promotions). They still open normally when you click them |
| **Apps** | Uninstalls pre-installed trial antivirus, maker promotions, pre-installed games and trials **you** pick by name. Updates outdated apps one by one |
| **Storage** | Windows' own cleanup: old temporary files and Windows Update leftovers. Turns on Storage Sense. Never your files, never Downloads |
| **Power and heat** | Power mode, the maker's performance mode, back to the normal Balanced plan if a tweak tool changed it |
| **Screen and games** | Refresh rate (many laptops ship at 60 Hz on a 120/144 Hz screen), games on the big GPU, Game Mode, background recording |
| **Updates and security** | Installs pending updates, updates Defender and runs a quick scan, turns protections **on** |
| **Clutter and privacy** (optional) | Tips, suggestions, ads, lock-screen promotions, Start recommendations, widgets |

**What it never touches:** Defender, the firewall, UAC, Memory integrity, Windows Update, Windows services, drivers, the page file, hibernation, BIOS settings, your files, your accounts and passwords, and activation.

## Is this safe?

- **You approve every change.** The health check, measurements and reading settings are read-only. Nothing changes until you reply to the plan.
- **Restore point first.** Before the first change, the AI makes a System Restore point and writes `rollback.md` with every original value. Registry values are backed up to `.reg` files before they change.
- **Only Windows' own tools.** Settings, PowerShell commands built into Windows, your laptop maker's app, and the apps you already have. No downloaded "optimizer", "debloat" or "cleaner" tools: they change hundreds of things at once.
- **Admin steps are shown first.** Anything that needs admin rights goes into a small script in your folder that the AI shows and explains. Windows then asks you to click **Yes**.
- **One stage at a time.** After each stage the AI re-checks. If something got worse or stopped working, it undoes that stage.
- **Security only goes up.** The AI never turns off Defender, the firewall, UAC, Memory integrity, BitLocker or Windows Update, even if you ask casually.
- **Work and school laptops are left alone.** If your organisation manages the laptop, the AI measures and advises only.

## Privacy

- The AI never types or repeats passwords, PINs, BitLocker recovery keys or product keys.
- It doesn't repeat your user name, PC name, email, serial number, IP addresses, Wi-Fi names or the names of your files in the chat or in the report. App names and folder sizes are fine.
- The files it creates stay in your folder on your laptop. If you use a cloud AI, what you paste into the chat goes to that AI service, like any chat.

## What you need

| You need | Details |
|---|---|
| **A Windows 10 or 11 laptop or desktop** | Any brand. Plugged into its charger |
| **An AI assistant** | Claude Code / the Claude desktop app, Codex, Gemini CLI or Copilot CLI (the AI runs the commands itself), **or** any chat AI like ChatGPT, Claude.ai, Gemini or Copilot (you copy one command at a time) |
| **Admin rights** (for a few steps) | Most Windows home laptops have them. Without them the AI skips the admin steps and says so |
| **45–90 minutes** | More if Windows updates need to install. You can stop and continue later |

## Step-by-step

### Step 1: Plug in and back up
- Plug the laptop into its charger. Close your apps and save your work.
- It's always wise to have your important files backed up (OneDrive, Google Drive or an external drive). Nothing in this prompt touches your files, but a backup protects you from anything.

### Step 2: Make a folder
Make a new empty folder, for example `Documents\laptop-tune`. The AI saves its measurements, the plan, `rollback.md` and the report there.

### Step 3: Give the prompt to your AI

**Option A: an AI that can run commands** (Claude Code or the Claude desktop app's Code tab, Codex, Gemini CLI, Copilot CLI). Open it in the folder from Step 2 and paste the prompt. It runs the measurements itself. For changes in the Settings app, it opens the exact page and tells you what to click.

**Option B: a chat AI** (ChatGPT, Claude.ai, Gemini or Copilot, in the browser or the app). Paste the prompt. Open PowerShell in your folder: open the folder in File Explorer, click the address bar, type `powershell` and press Enter. The AI gives you one command at a time: paste it into PowerShell, press Enter, and paste the output back into the chat.

**Short on time?** Tell the AI "quick" after pasting the prompt. It skips the boot-time measurement and the heat test, and offers only the clearest fixes.

You can talk to the AI in Hindi, Tamil, Telugu, Bengali, Marathi or any language. Commands and setting names stay in English.

### Step 4: The admin prompt
A few steps need admin rights: making the restore point, reading Windows' boot-time log and disk wear, and Windows' own cleanup. The AI writes those commands into a small file in your folder (`admin_1.ps1`, `admin_2.ps1`...), shows you the whole file and explains each line. Windows then asks *"Do you want to allow this app to make changes to your device?"*. Click **Yes** only if you've read what will run. In a chat AI (Option B), you open **Terminal (Admin)** yourself (right-click the Start button) and paste the lines.

### Step 5: Review the plan
The AI shows a numbered table. Each item has the current value, the new value, the reason (from your measurements), the risk, who does it, and how to undo it.

| Group | What it is | Default |
|---|---|---|
| **Group A** | Clear fixes with low risk (restore point, pending updates, Defender scan, power mode stuck on battery saving, Windows cleanup when space is short) | Pre-selected |
| **Group B** | Recommended for your laptop: the start-up apps and apps to remove (by name), refresh rate, browser memory settings, app updates | Pick what you want |
| **Group C** | Advanced experiments, tested one at a time and kept only if they help | Off |
| **Group S** | Security quick wins (only turning protections on) | Off |
| **Group P** | Clutter and privacy: tips, ads, suggestions, widgets | Off |
| **Group D** | Free advice only you can act on (browser habits, maker's app modes, battery limit, vents, your files) | Advice |

Reply like this:

```
go                  apply Group A
go, except A3       Group A without A3
go + B1, B2         Group A plus B1 and B2
go + all B          Group A and all of Group B
go + S + P          add security and clutter/privacy items
only B1             just B1
```

### Step 6: Let it apply the changes
The AI applies the changes in stages: updates and security, storage, apps, start-up apps, power and display, clutter. It re-checks after each stage. Settings-app changes are done by you, on the page the AI opens, with exact clicks. If a stage needs a restart, the AI saves its progress first. After the restart, open the AI in the same folder and say "continue".

### Step 7: Check everything works
The AI asks you to check Wi-Fi, Bluetooth, sound, the camera, the touchpad, the function keys, fingerprint or face sign-in, the printer, and the apps you said must keep working. If something doesn't work, it undoes the related change first.

### Step 8: Restart twice and read your report
Restart twice (Start → Power → **Restart**, not Shut down) so Windows logs new boot times. Then the AI measures everything again the same way and writes `report.md`:
- a one-line summary (for example "Start-up 58 s → 31 s, start-up apps 17 → 6, 14 GB freed, screen 60 → 144 Hz"),
- a before/after table,
- what changed and what helped most, honestly,
- what still limits the laptop, as facts, with a free next step,
- how to undo everything.

## How to undo

- **One change:** `rollback.md` lists the original value and where to change it back. Store apps come back from the Microsoft Store.
- **Registry values:** double-click the `.reg` backup in your folder.
- **Everything:** System Restore to the restore point made at the start (Start → type `rstrui` → pick the point named "Before laptop tune"). It doesn't touch your personal files.
- The AI never resets your PC.

## Files the AI creates

| File | What it is |
|---|---|
| `system_before.txt`, `health_before.md` | Windows, hardware and health check |
| `idle_before.csv`, `processes_before.txt` | 60 seconds of idle CPU, memory and disk use; the heaviest apps |
| `startup_before.md` | Every app that starts with Windows, on or off |
| `cpu_before.txt` | CPU test and 60-second heat test |
| `storage_before.txt` | Free space and folder sizes (no file names) |
| `boot_before.csv`, `boot_slowdowns.txt` | Windows' own boot times, and what Windows says slowed start-up |
| `battery_before.xml` | Battery report (contains your PC name and battery serial: don't share it) |
| `apps_before.csv`, `apps_store_before.csv` | Installed apps |
| `settings_before.md`, `baseline.md` | Current settings and the baseline numbers |
| `plan.md` | The plan you approved |
| `rollback.md`, `backup_*.reg` | How to undo every change |
| `change_log.csv`, `progress.md` | What was done, and where to continue after a restart |
| `*_after.*`, `report.md` | The after measurements and the final report |

## Troubleshooting

| Problem | Fix |
|---|---|
| PowerShell won't open, or says it's blocked | The laptop may be in **S mode**. The AI can still guide you through Settings with screenshots. Leaving S mode is free but one-way: your choice |
| "Running scripts is disabled on this system" | The AI runs its admin scripts with `-ExecutionPolicy Bypass` for that one window. It never changes your system's policy. For normal commands, paste them directly instead of running a file |
| I clicked **No** on the admin prompt | Fine. The AI skips those steps and marks them "not measured (no admin)" |
| My account isn't an administrator | The admin prompt asks for an admin's password. Ask the laptop's owner, or skip those steps |
| The AI lost track after a restart | Open it again in the same folder and say "continue". It reads `progress.md` |
| "Some settings are managed by your organization" | It's a work or school laptop, or a tool set policies. The AI skips those settings |
| Boot time says "not measured" | Windows' boot log needs admin rights, or it was empty. Everything else still works |
| An app disappeared from the start-up list but I need it | Settings → Apps → Startup → switch it back on |
| I removed an app by mistake | Reinstall it from the Microsoft Store or the maker's website. `rollback.md` says where it came from |
| The laptop is slower after a change | Tell the AI. It undoes that stage using `rollback.md` |
| Windows Update shows an error | The AI never changes update settings. Run Settings → System → Troubleshoot → Other troubleshooters → Windows Update, or ask the AI to check `component_store.txt` |
| The heat test shows a big drop | Use the laptop on a hard, flat surface, check the vents aren't blocked, and pick "Balanced" or "Performance" in the maker's app |
| The output in a chat AI is very long | Paste it anyway, or attach the saved file from your folder |

## FAQ

**Will it make an old laptop feel new?** Often it helps a lot. Too many start-up apps, a nearly full disk, a stuck power mode or an expired trial antivirus are common and fixable. But no setting changes the hardware: if 8 GB of RAM is always full or the laptop has a hard disk, the report says so plainly.

**Will it tell me to buy more RAM or a new laptop?** No. The prompt forbids it. Every suggestion uses what you already have.

**Is it the same as the "debloat" scripts on GitHub?** No. Those scripts change many things at once, some can't be undone, and some turn off security or updates. This prompt measures first, changes only what your numbers point to, asks before each change, makes a restore point, and keeps a record to undo everything.

**Does it remove Microsoft apps like Copilot, Teams or OneDrive?** Only if you choose to. It asks you about "your choice" apps one by one. It never removes the Store, Edge, Windows Security or anything Windows needs.

**Does it turn off telemetry?** It offers the choices Windows itself gives in Settings (optional diagnostic data off, tailored experiences off, ads off). It doesn't use hacks that block Windows services, because those can break updates.

**Does it work on Windows 10?** Yes. It also tells you whether your PC still gets security updates.

**Will it update my BIOS or drivers?** It installs updates from Windows Update. BIOS and maker updates are advice only, because a failed BIOS update can stop a laptop from starting.

**Is it safe on a gaming laptop?** Yes. It doesn't overclock or change fan curves. It uses the maker's own modes and Windows' settings. It never turns off Memory integrity or other security for frame rates.

**Can I use it on a work laptop?** Only for measurements and advice. It changes nothing on a laptop your organisation manages.

**Do I need a paid AI subscription?** No. Option B works with the free versions of ChatGPT, Claude.ai, Gemini and Copilot.

**The prompt is too long for my AI.** Download `PROMPT.md` and attach it to the chat instead of pasting.

## Report your laptop

Tried it? Tell us how it went, especially your before/after table. Every report helps the prompt handle more laptops.

➡️ **[Report your laptop](https://github.com/beebom-team/windows-laptop-optimizer-prompt/issues/new?template=laptop-report.yml)** (needs a free GitHub account). Include the prompt version (the first line of the prompt), the laptop model, Windows version, RAM and disk type, which AI you used, which step had a problem (if any), and the before/after table from your `report.md`. Don't paste your user name, PC name, serial number or product key.

## More prompts from Beebom

Free copy-paste prompts in the same style, for your other devices:

- **[Wi-Fi Router Optimizer Prompt](https://github.com/beebom-team/wifi-router-optimizer-prompt)**: measures your Wi-Fi and internet, then tunes your router's settings with your approval. Works with JioFiber, Airtel, TP-Link and any home router.
- **[Android Phones Debloat Prompt](https://github.com/beebom-team/android-debloat-prompt)**: removes pre-installed bloatware from your Android phone over a USB cable, with an undo file for every app. No root needed.

## Credits

Created by Ramjie Wassane from [Beebom](https://beebom.com).

Built on public work by others:
- Microsoft's [Tips to improve PC performance in Windows](https://support.microsoft.com/windows/b3b3ef5b-5953-fb6a-2528-4bbed82fba96): the order of checks (updates, start-up apps, storage, power mode, visual effects, malware) and the warning that older hardware has limits.
- Microsoft's [ms-settings page list](https://learn.microsoft.com/windows/apps/develop/launch/launch-settings-app): how the AI opens the exact Settings page for you.
- [Win11Debloat](https://github.com/Raphire/Win11Debloat) and [Chris Titus Tech's WinUtil](https://github.com/ChrisTitusTech/winutil): inspiration for the clutter, ads and pre-installed app categories, and for making a restore point before any change. This prompt deliberately leaves out their riskier options (turning off BitLocker or driver updates, service changes, bulk app removal).

Use at your own risk. Every laptop is different, so read every item before you approve it.
