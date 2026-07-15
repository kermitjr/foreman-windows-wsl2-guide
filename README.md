# Foreman on Windows: the WSL2 install guide

Foreman's `init` and `blast` scripts are zsh scripts with POSIX assumptions. On a Mac they just run. Windows has no zsh (Git Bash included), so on Windows Foreman runs inside WSL2 Ubuntu: a real Linux environment built into Windows. This guide takes a Windows user from a bare machine to a working `foreman init`, tested end to end on a Windows 11 VM in July 2026.

The good news: WSL2 can execute Windows programs directly, so anything expensive already installed on the Windows side (like an Ollama model that weighs 18GB) gets reused, not re-downloaded. Only small tools get installed inside Ubuntu.

---

## 0. Checklist before you start

- Windows 11, or Windows 10 version 21H2 or later.
- Administrator rights.
- Virtualization enabled. On bare metal this is a BIOS/UEFI setting (usually on by default). If Windows itself runs inside a VM, nested virtualization must be enabled on the host or WSL2 will not start.
- Subscriptions/accounts as desired: Claude (for Claude Code), ChatGPT (for Codex), a Google account (for a free Gemini API key, used as the Foreman brain).
- Optional: Ollama for Windows with a local model already pulled. If present, it gets wrapped, not reinstalled.

**How to tell which shell you are in (this bites everyone once).** `PS C:\Users\You>` is PowerShell: Windows commands only. `you@machine:~$` is Ubuntu: that is where every `sudo` and `apt` command in this guide runs. If PowerShell complains that `&&` is "not a valid statement separator" or that "Sudo is disabled on this machine," you pasted a Linux command into the wrong window.

## 1. Install WSL2 Ubuntu

In an elevated (Run as administrator) PowerShell:

```powershell
wsl --install -d Ubuntu
```

Reboot if it asks. Then launch **Ubuntu** from the Start menu. On first launch it asks you to create a UNIX username and password. This password is what `sudo` wants later; it has nothing to do with your Windows password.

Already have WSL? Check with `wsl -l -v` in PowerShell. You want version 2.

Everything from here on runs inside the Ubuntu window.

## 2. Base tools inside Ubuntu

```bash
sudo apt update
sudo apt install -y zsh git curl python3 python3-pip python-is-python3 build-essential
```

zsh is the whole reason we are in WSL. `python-is-python3` makes `python` resolve as well; Foreman calls `python3`, which is native here.

## 3. Node and the agent CLIs

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g @anthropic-ai/claude-code @openai/codex
```

Authenticate both. Each opens a browser OAuth flow (the browser pops on the Windows side, which is fine):

```bash
claude       # complete the login, then exit
codex        # complete the login, then exit
```

Use the subscription login, not an API key. Note that auth is per environment: being logged in on the Windows side does not carry into WSL2. This is a one-time step.

## 4. Reuse the Windows Ollama (skip if you do not run Ollama)

Do not reinstall Ollama or re-pull models inside WSL2. Wrap the Windows executable instead. First find it, in PowerShell:

```powershell
where.exe ollama
```

Convert the path to WSL form: `C:\Users\...` becomes `/mnt/c/Users/...`, backslashes become forward slashes. Then in Ubuntu, create the wrapper (replace the path with yours):

```bash
sudo tee /usr/local/bin/ollama >/dev/null <<'EOF'
#!/usr/bin/env bash
exec "/mnt/c/Users/YOURNAME/AppData/Local/Programs/Ollama/ollama.exe" "$@"
EOF
sudo chmod +x /usr/local/bin/ollama
```

Test it:

```bash
ollama list          # should show your models, served by the Windows daemon
```

Foreman now detects Ollama and routes the cheap tier to your local model with zero duplicate downloads. If you never installed Ollama on Windows, either install it natively inside Ubuntu or skip this; Foreman works without it.

## 5. Gemini API key for the Foreman brain

Foreman's brain field (orchestration, planning, chat) accepts API keys or Ollama only; subscription CLIs do not plug into that one role. A free Gemini key is the best fit: fast, strong reasoning, and effectively free at brain-call sizes on the AI Studio free tier.

1. Go to **aistudio.google.com** and sign in.
2. Click **Get API key**, then **Create API key** (a new project is fine).
3. Copy the key (starts with `AIza...`).

Then in Ubuntu:

```bash
echo 'export GOOGLE_API_KEY="PASTE_KEY_HERE"' >> ~/.bashrc
echo 'export GOOGLE_API_KEY="PASTE_KEY_HERE"' >> ~/.zshrc
source ~/.bashrc
```

Keep the key out of anything under `/mnt/c` that syncs to the cloud (Nextcloud, Dropbox, OneDrive). It belongs in the WSL2 shell rc files only.

Fallback if you skip this: pick your Ollama model as the brain at init. It works, but on CPU a slow local model can trip Foreman's 30-second brain-call timeout.

## 6. Install Foreman

```bash
curl -fsSL https://raw.githubusercontent.com/FuFicFac/foreman-company-builder/main/scripts/install.sh -o /tmp/foreman-install.sh
less /tmp/foreman-install.sh          # read it before running
zsh /tmp/foreman-install.sh
source ~/.zshrc                        # or: source ~/.bashrc
```

## 7. Initialize

```bash
foreman init
```

Expect it to find Claude, Codex, and Ollama, probe each with a one-word test, and assign roles (builder: Claude Sonnet; inspector: Codex, a different provider for independent inspection; cheap: your Ollama model). When it asks for the brain, pick **Google / Gemini** (it appears because `GOOGLE_API_KEY` is set).

## 8. Point Foreman at your game plan

Your Windows filesystem is visible from Ubuntu at `/mnt/c/...`. Put your company charter or game-plan file wherever you like on the Windows side and read it from WSL:

```bash
cat "/mnt/c/PATH/TO/YOUR/game-plan.md"
```

Then stand up your first company, for example with the Little Publishing House package:

```bash
foreman lph new "/mnt/c/PATH/TO/YOUR/company-folder" \
  --title "Your Company" \
  --stage "describe where you actually are" \
  --mode hermes \
  --goal "your first goal"

foreman lph doctor "/mnt/c/PATH/TO/YOUR/company-folder"
foreman lph heartbeat "/mnt/c/PATH/TO/YOUR/company-folder"
```

---

## Optional: let an agent do steps 2 through 6

Once Claude Code is installed and logged in inside Ubuntu (the short version: run the step 2 apt line, then `sudo npm install -g @anthropic-ai/claude-code`, then `claude` to log in), you can hand the rest of this guide to the agent. Start it with `cd ~ && claude` and paste:

> Read `<PATH TO THIS GUIDE AS /mnt/c/...>` and execute steps 2 through 6. You are in WSL2 Ubuntu. Rules: (1) STOP and ask me to act at any step needing a browser login (`claude`, `codex`), my sudo password, or the Gemini API key in step 5; do not try to bypass. (2) For the Ollama wrapper in step 4, first run `powershell.exe -c "where.exe ollama"` to get the real Windows path, convert it to `/mnt/c/...` form, and use that exact path. (3) For step 5, pause and ask me for the key, write the export line into `~/.bashrc` and `~/.zshrc`, and never print the key back to the screen or into any synced folder. (4) Do NOT run `foreman init` yourself; set everything up to that point, verify `ollama list`, `claude --version`, `codex --version`, and that `GOOGLE_API_KEY` is set in a fresh shell, then hand back so I run `foreman init` and pick the brain. (5) After each step, confirm it succeeded before moving on. Skip step 1, and skip anything already done.

The human does exactly four things: the WSL install and reboot, two browser logins, and pasting the Gemini key. The agent does the rest.

---

## Notes and gotchas

- **PowerShell vs Ubuntu.** The single most common failure is pasting Linux commands into PowerShell. See the checklist note in section 0.
- **PaperClip detection is optional.** `foreman init` looks for PaperClip on `localhost:3100/3000/8080`. If PaperClip runs on the Windows side, WSL2 only reaches Windows localhost with mirrored networking: create `%UserProfile%\.wslconfig` containing `[wsl2]` and `networkingMode=mirrored`, then run `wsl --shutdown` and reopen Ubuntu. Headless Foreman does not need any of this.
- **Auth is per environment.** Windows-side logins do not carry into WSL2. Log in once inside Ubuntu and it sticks.
- **Big models stay on Windows.** Only the thin wrapper lives in WSL2. If the machine later gets a GPU, the same Windows Ollama gets faster and WSL2 keeps calling it unchanged.
- **Nested virtualization.** If Windows runs inside a VM (Unraid, Proxmox, ESXi), enable nested virtualization on the host first, or `wsl --install` fails with a virtualization error.
- **File access both ways.** Ubuntu sees Windows at `/mnt/c/...`. Windows sees Ubuntu at `\\wsl$\Ubuntu\home\...` in Explorer. Keep Foreman workspaces on whichever side you prefer; `/mnt/c` paths work fine in Foreman commands.
