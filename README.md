# Install Encoric and connect Claude Code or Codex

[Encoric](https://encoric.com/) is a TikTok slideshow maker by [Kovus](https://encoric.com/about) for **Windows, macOS and Linux**. Your AI agent connects to the desktop app through its local Model Context Protocol (MCP) server. You can check the connection without signing in to TikTok, setting up a posting service or making a post.

[Watch the 75-second walkthrough and download the five example slides](https://encoric.com/guides/tiktok-photo-carousel).

Already installed? [Connect your agent](#connect-your-agent) or [check the connection](#check-the-connection).

## Before you start

The [Windows, macOS and Linux installers](https://encoric.com/download) are available without signing in. To use the app you need a one-off licence and access to your own AI agent. [Check pricing and requirements](https://encoric.com/faq) before buying. This repository contains documentation and an optional draft workflow. The desktop app is distributed separately.

- Get your Encoric licence key from your purchase email. If you already bought a licence, you can [request another copy](https://encoric.com/licence).
- Install and sign in to Claude Code or Codex on the same computer. Encoric uses your existing agent account. For Codex, Node.js must be available on the agent’s `PATH`. To check the current terminal, run `node --version`.
- For rendering slides, install Google Chrome or Microsoft Edge for all users. On Linux, use the official Chrome or Edge `.deb`, or Debian’s `chromium` package. Encoric can’t use a Snap or Flatpak browser for rendering.

## Install the desktop app

Choose your installer on the [official download page](https://encoric.com/download). Compare its SHA-256 checksum with the value beside that exact file before opening it. The commands below assume you’re in the download folder and use **version 0.3.1** as an example. For another version, substitute the exact downloaded filename.

If the checksum differs, stop. Download a fresh copy from the official page and contact [Encoric support](mailto:hello@encoric.com) if it still differs.

### Windows 10 or 11 · x64

Download the `.exe`. In PowerShell, calculate the checksum.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Encoric-Setup-0.3.1.exe
```

Once the hash matches, open the installer and follow its prompts. The Windows installer for 0.3.1 is unsigned, so Windows may show a warning. The [Windows installation notes](https://encoric.com/download#install-windows) explain what to expect.

### macOS 13 Ventura or later

In **About This Mac**, check whether you have an Apple silicon or Intel Mac. Download the matching `.dmg`. In Terminal, run the command for your processor.

| Mac | Checksum command |
| --- | --- |
| Apple silicon | `shasum -a 256 ./Encoric-0.3.1-arm64.dmg` |
| Intel | `shasum -a 256 ./Encoric-0.3.1-x64.dmg` |

Once the hash matches, open the disk image, drag **Encoric.app** into **Applications** and open it from there.

### Ubuntu 22.04, Ubuntu 24.04 or Debian 12 · x64

Use a desktop session with GNOME Keyring available. Download the `.deb`, then calculate the checksum in Terminal.

```sh
sha256sum ./encoric_0.3.1_amd64.deb
```

Only after the checksum matches, install the package.

```sh
sudo apt install ./encoric_0.3.1_amd64.deb
```

Open **Encoric** from the applications menu.

## Connect your agent

1. Open Encoric, enter your licence key in **Enter your licence key** and select **Activate**. Leave the app running.
2. Go to **Agents → Outside agents**. Under **Local server**, check that **Let agents use Encoric** is on and the status reads **Running**.
3. Under **Add Encoric to an agent app**, find your agent and follow the matching row.

| Agent | Setup |
| --- | --- |
| Claude Code | Select **Add** beside **Claude Code**. Review the change to your Claude Code user settings, confirm **Add**, then start a new Claude Code session. |
| Codex | Select **Add** beside **Codex**. Review the relay entry for your Codex configuration, confirm **Add**, then start a new Codex session. |

**Added** means Encoric found its settings entry. Confirm the agent can actually reach the app with the check below.

Claude Code connects directly over local HTTP. Codex starts a local Node.js relay that reads Encoric’s connection settings. The app fills in machine-specific details for you. Keep your licence key, tokens, copied setup commands and configuration files out of chat, screenshots and issue reports.

## Check the connection

The read-only `status` tool can return local paths, account handles and post counts to your agent. Use an agent you trust with those details. The prompt below limits what it displays back to you.

> Call only the Encoric MCP tool `status` once with no arguments. Show me only the desktop app version from `app.version` and the format IDs from `formats`. If the tool is unavailable, say so and stop. Don’t use the terminal, read files or make changes.

For version 0.3.1, a successful **summary** should look like this.

```text
Encoric 0.3.1
Slide formats  9:16, 3:4, 4:5
```

Confirm a new successful `status` call appears in **Encoric → Agents → Activity**. This checks the connection. It does not test rendering or posting.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Not on this PC** | Open the agent on this computer, finish sign-in, then choose **Check again** in Encoric. |
| **Out of date** | Select **Update**, review and confirm the change, then start a new agent session. Claude Code needs an update after you rotate Encoric’s token. |
| **Added** but no new Activity entry | Check that the server is running. Restart the agent session. For Codex, verify that its environment can find Node.js. |
| **Can’t change** | Read the reason shown beside the agent. See the [MCP setup reference](https://encoric.com/mcp-server#connect) for the settings each agent uses. |
| The connection works but rendering fails | Check the browser requirements above and the [platform installation notes](https://encoric.com/download). A successful connection alone does not verify the browser. |

To disconnect one client, open **Agents → Outside agents**, select **Remove** beside that agent and review the change before confirming it.

## Make a first draft

Once you’ve added a product and photos you can use, try this in the connected agent.

> Use my product and five photos from my Encoric library to draft a 4:5 carousel. Ask which product if there’s more than one. Run the slide checks, render and verify the result, then show me the draft. Stop before preparing or scheduling a post.

The optional [draft workflow](skills/encoric-draft/SKILL.md) describes those steps for agents. Open **Carousels** to inspect the verified draft. The **Review** queue is for posts you prepare separately. Upload your exported slides in TikTok yourself or connect your own Zernio account to post from Encoric. Zernio has its own pricing. You decide whether to approve and consent to posting.

### A five-photo example

[Follow the Portaro example](examples/espresso.md) to see a finished 4:5 set, its prompt and the crop checks. Substitute your own product and five photos you have permission to use.

![Five espresso slides showing a dose, a yield measurement, a grinder adjustment and a recipe note](examples/espresso.jpg)

### Verification · 12 December 2026

The installed Encoric 0.3.1 app on Linux returned 97 tools and the three formats above through its bundled MCP relay. In a separate, isolated development build of 0.3.1, a local MCP client created and verified a five-slide carousel. No accounts were connected or posts prepared in that demo. The instructions for Claude Code and Codex follow the app’s setup screens. Each client needs its own connection check after setup.

[Supported tools](https://encoric.com/mcp-server) · [Release history](https://encoric.com/changelog) · [Support](mailto:hello@encoric.com)

Encoric is made by [Kovus](https://kovus.dev/). The documentation and workflow files in this repository are MIT licensed ([LICENSE](LICENSE)); the Encoric app is not ([terms](https://encoric.com/terms)).
