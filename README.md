# Encoric MCP server: make TikTok carousels with Claude Code or Codex

[Encoric](https://encoric.com/) is a desktop app for making TikTok photo carousels, also called slideshows. It runs on **Windows, macOS and Linux** and includes a local MCP (Model Context Protocol) server, so your own AI agent can draft, check and render the slides. A licence costs **US$99 once** for the first 50 licences, then US$149. Agents can prepare a post, but only you can approve it.

This guide covers installing the app, connecting an agent and making a first draft. You can check the connection without signing in to TikTok or making a post.

| | |
| --- | --- |
| **Suits** | People who already use an AI agent and want their drafts and photos kept on their own computer |
| **Price** | US$99 once for the first 50 licences, then US$149. Updates are included. There’s no free trial, but you can get a [full refund within 14 days](https://encoric.com/terms). |
| **You also need** | Your own AI agent account, plus Google Chrome or Microsoft Edge |
| **Runs on** | Encoric 0.4.2 for Windows 10 or 11 (x64), Apple silicon Macs (macOS 13 or later), Ubuntu 22.04 and 24.04, and Debian 12 and 13 (x64). Intel Macs stay on 0.3.1. |
| **Connects to** | Claude Code, Codex, Antigravity, Cursor and Claude Desktop. The steps below cover Claude Code and Codex. |
| **MCP tools** | 132 in 0.4.2. None of them can approve or publish a post. |
| **Slide formats** | 9:16, 3:4 and 4:5 |
| **Posting** | Upload the slides yourself, join the optional Encoric Cloud pilot for one TikTok account, or connect your own Zernio account |

Want to see it first? [Try the browser demo](https://encoric.com/#demo) or [watch the 75-second walkthrough and download its five slides](https://encoric.com/guides/tiktok-photo-carousel). Already installed? [Connect your agent](#connect-your-agent).

## Before you start

You can [download the installers](https://encoric.com/download) without signing in, but the app needs a licence key to run. This repository holds documentation and an optional draft workflow. The desktop app is distributed separately.

- Your licence key is in your purchase email. If you’ve lost it, [request another copy](https://encoric.com/licence).
- Install and sign in to Claude Code or Codex on the same computer. Encoric uses your existing agent account.
- Install Node.js 18 or newer. Codex needs it on its `PATH`. Run `node --version` in the terminal you use for Codex.
- To render slides, install Google Chrome or Microsoft Edge for all users. On Linux, use the official Chrome or Edge `.deb`, or Debian’s `chromium` package. Encoric can’t render with a Snap or Flatpak browser.

### Upgrading from 0.3.1

Encoric doesn’t update itself, and 0.3.1 won’t tell you about 0.4.2. Back up before you install the new version.

1. Open **Settings → Data** and note your data folder.
2. Close Encoric completely, including its tray icon.
3. Copy the whole data folder somewhere safe.

Version 0.4.2 upgrades the folder one way. Encoric 0.3.1 can’t open it afterwards, and the automatic backup doesn’t include every media file. See the [upgrade notes](https://encoric.com/download#updates).

## Install the desktop app

Get your installer from the [download page](https://encoric.com/download) and compare its SHA-256 checksum with [the value listed for that file](https://encoric.com/download#checksums) before opening it. The commands below assume you’re in the download folder. If you have a newer version, use its filename.

If the checksum differs, stop. Download a fresh copy from the official page and contact [Encoric support](mailto:hello@encoric.com) if it still differs.

### Windows 10 or 11 · x64

Download the `.exe`. In PowerShell, calculate the checksum.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Encoric-Setup-0.4.2.exe
```

Once the hash matches, open the installer and follow its prompts. The Windows installer is unsigned, so Windows may show a “Windows protected your PC” notice. The [Windows installation notes](https://encoric.com/download#install-windows) explain what to expect.

### macOS 13 Ventura or later

In **About This Mac**, check whether you have an Apple silicon or Intel Mac. Download the matching `.dmg`. In Terminal, run the command for your processor.

| Mac | Version | Checksum command |
| --- | --- | --- |
| Apple silicon | 0.4.2 | `shasum -a 256 ./Encoric-0.4.2-arm64.dmg` |
| Intel | 0.3.1 | `shasum -a 256 ./Encoric-0.3.1-x64.dmg` |

Once the hash matches, open the disk image, drag **Encoric.app** into **Applications** and open it from there.

### Ubuntu 22.04 or 24.04, Debian 12 or 13 · x64

Use a desktop session with GNOME Keyring available. Download the `.deb`, then calculate the checksum in Terminal.

```sh
sha256sum ./encoric_0.4.2_amd64.deb
```

Only after the checksum matches, install the package.

```sh
sudo apt install ./encoric_0.4.2_amd64.deb
```

Open **Encoric** from the applications menu.

## Connect your agent

1. Open Encoric, enter your licence key in **Enter your licence key** and select **Activate**. Leave the app running.
2. Go to **Agents → Outside agents**. Under **Local server**, check that **Let agents use Encoric** is on and the status reads **Running**.
3. Under **Use my own agent**, find Claude Code or Codex. If you can’t see yours, open **Other agent apps**.
4. Select **Add**, review the change to the agent’s settings and confirm it.
5. Start a new Claude Code or Codex session.

**Added** means Encoric found its settings entry. Use the check below to confirm the agent can reach the app.

On an Intel Mac with 0.3.1, the agent list is under **Add Encoric to an agent app** instead.

Codex connects through a small local Node.js relay. In 0.4.2, new Claude Code connections use the relay too when Encoric finds a working Node.js 18 or newer. Otherwise Claude Code connects over local HTTP and needs Encoric open. Encoric fills in the details for your computer. Keep your licence key, tokens, copied setup commands and configuration files out of chat, screenshots and issue reports.

For Antigravity, Cursor or Claude Desktop, see the [MCP setup reference](https://encoric.com/mcp-server#connect).

## Check the connection

The read-only `status` tool can return folder locations, account handles and post counts to your agent. Use an agent you trust with those details. The prompt below limits what it displays back to you.

> Call only the Encoric MCP tool `status` once with no arguments. Show me only the desktop app version from `app.version` and the format IDs from `formats`. If the tool is unavailable, say so and stop. Don’t use the terminal, read files or make changes.

For version 0.4.2, a successful **summary** should look like this.

```text
Encoric 0.4.2
Slide formats  9:16, 3:4, 4:5
```

Confirm a new successful `status` call appears in **Encoric → Agents → Activity**. This checks the connection. It doesn’t test rendering or posting.

In 0.4.2 you can also select **Test** beside an added agent. Encoric gives you a prompt to paste into a new session within five minutes, then asks whether a sample picture appeared.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Not on this computer** (**Not on this PC** in 0.3.1) | Check that the agent is installed and its command is on your `PATH`. Restart Encoric if the path changed, then choose **Check again**. |
| **Out of date** | Select **Update**, review and confirm the change, then start a new agent session. Connections over HTTP need this after a token or port change. |
| **Added** but no new Activity entry, or Codex times out while Encoric is closed | Open Encoric, wait for **Running**, then start a fresh agent session and try the check again. Make sure Codex can find Node.js 18 or newer. |
| Claude Code says the folder isn’t trusted | Start Claude Code in a folder you already trust, then try the check again. |
| **Can’t change** | Read the reason shown beside the agent. See the [MCP setup reference](https://encoric.com/mcp-server#connect) for the settings each agent uses. |
| The connection works but rendering fails | Check the browser requirements above and the [platform requirements](https://encoric.com/download#requirements). A successful connection doesn’t test the browser. |

To disconnect an agent, open **Agents → Outside agents**, select **Remove** beside it and review the change before confirming.

## Make a first draft

Once you’ve added a product and photos you can use, try this in the connected agent.

> Use my product and five photos from my Encoric library to draft a 4:5 carousel. Ask which product if there’s more than one. Run the slide checks, render and verify the result, then show me the draft. Stop before preparing or scheduling a post.

The optional [draft workflow](skills/encoric-draft/SKILL.md) describes those steps for agents. Open **Carousels** to inspect the verified draft. The **Review** queue is for posts you prepare separately.

### A five-photo example

[Follow the Portaro example](examples/espresso.md) to see a finished 4:5 set, its prompt and the crop checks. Substitute your own product and five photos you have permission to use.

![Five espresso slides showing a dose, a yield measurement, a grinder adjustment and a recipe note](examples/espresso.jpg)

## Post it when you’re ready

Exporting a carousel doesn’t publish it. You have three ways to post.

- **Upload it yourself.** Move the exported images to your phone and add them in TikTok in order.
- **Encoric Cloud pilot.** In 0.4.2 you can link one TikTok account and approve each post for delivery now or later. See [how to post a photo carousel](https://encoric.com/guides/tiktok-publishing).
- **Your own Zernio account.** This also supports TikTok drafts. Zernio sets its own prices.

You choose the account, check the caption and give consent for each post. An agent can’t do that for you.

## What we checked

**28 December 2026, version 0.4.2.** We downloaded the Windows, Apple silicon and Linux installers and the Intel Mac 0.3.1 disk image, and all four matched their published checksums. We checked the screen names, `status` output and draft workflow tools against the 0.4.2 source. We haven’t repeated a full Claude Code or Codex session on 0.4.2.

**15 December 2026, pre-release 0.4.0 on Linux.** Claude Code 2.1.339 and Codex 0.177.1 each connected and returned the app version, all three formats and the same five-slide contact sheet. Codex created and verified the sample draft. These were scripted checks with no posting accounts connected.

**12 December 2026, version 0.3.1.** A local MCP client created and verified the five-slide example in a separate development build. No posts were prepared.

[Supported tools](https://encoric.com/mcp-server) · [Release history](https://encoric.com/changelog) · [Support](mailto:hello@encoric.com)

Encoric is made by [Kovus](https://kovus.dev/). The documentation and workflow files in this repository are MIT licensed ([LICENSE](LICENSE)); the Encoric app is not ([terms](https://encoric.com/terms)).
