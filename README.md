<div align="center">
  <img src=".github/media/icon.png" width="108" height="108" alt="">
  <h1>API Army Local</h1>
  <p><strong>Your Codex accounts and API keys, working as one team inside Claude Code and Codex.</strong></p>
  <p>When one account reaches its limit, the next one answers. Everything stays on your device.</p>
  <p>
    <a href="https://github.com/borma425/api-army-local/releases/latest/download/API-Army-Local-Windows-x64-setup.exe"><img src=".github/media/windows-download.png" width="188" height="55" alt="Download the Windows x64 installer"></a>
    <a href="https://github.com/borma425/api-army-local/releases/latest/download/API-Army-Local-Linux-x64.deb"><img src=".github/media/linux-download.png" width="188" height="55" alt="Download the Linux x64 Debian package"></a>
  </p>
  <p>
    <a href="https://github.com/borma425/api-army-local/releases/latest/download/API-Army-Local-Linux-x64.AppImage">Linux AppImage</a> ·
    <a href="https://github.com/borma425/api-army-local/releases/latest">Release notes</a> ·
    <a href="https://github.com/borma425/api-army-local/releases/latest/download/SHA256SUMS">SHA256SUMS</a>
  </p>
</div>

![The Sources screen shows the gold VIP badge and three Codex accounts with how long each plan stays valid, their 5-hour and weekly limits in green, amber and red, plus today's tokens, requests and API value.](.github/media/sources.png)

The screenshots show a demo workspace. Your screen shows your own accounts.

## Get started

1. **Get a CDK.** A CDK is the code that activates API Army Local on one computer. It looks like `LOCAL-XXXXXX-XXXXXX-…`. You get it from the seller.
2. **Install.** On Windows, run the installer. On Debian or Ubuntu, open the `.deb`. On other Linux systems, make the AppImage executable and open it.
3. **Activate.** Open API Army Local, paste your CDK and choose **Activate device**.
4. **Add sources.** In **Sources**, choose **Codex Account** to sign in with ChatGPT, **Gemini** for a Google AI Studio key, or **Custom API** for a cloud or local endpoint. For a Codex account, press **Get sign-in link**, then **Open in browser** or **Copy link**. Nothing opens until you choose.
5. **Turn on your tool.** In **Integrations**, turn on **Codex** or **Claude Code**. Start a new session in that tool.

## Your CDK

<table>
  <tr>
    <td width="50%"><img src=".github/media/activate.png" alt="The activation screen asks for a CDK and has an Activate device button."></td>
    <td width="50%"><img src=".github/media/license.png" alt="The License page shows the VIP badge, the CDK end date and 26 days left."></td>
  </tr>
</table>

- **One CDK, one computer.** A CDK activates one device. To move to a new computer, ask the seller to move your CDK.
- **The term starts when you activate.** A 30-day CDK gives you 30 days from the first activation, not from the day you bought it.
- **Always know where you stand.** The gold **VIP** badge at the top shows how many days your CDK has left, and the **License** page shows the exact end date. The app warns you 3 days before the end.
- **Works offline for a day.** The app renews its license every 6 hours while it's open, and keeps working for up to 24 hours without internet.
- **Renew without losing anything.** If your CDK ends or is paused, the app stops sending requests. Your accounts and settings stay saved. Renew with the seller, then press **Check renewal** or enter your new CDK.

## Sources that work together

There are no groups to set up. Every source you add and leave running joins one shared pool. When two sources have the same model, for example a Codex account and a Custom API that both offer `gpt-5.5`, requests for it are shared between them. When one is busy, resting at its limit or out of balance, the same request goes to the other one, with no error in your tool. Priority decides who goes first, and sources with the same priority take turns.

![The How it works page shows Claude Code asking for gpt-5.5: the Codex account is resting at its limit, so the Custom API answers.](.github/media/how-it-works.png)

The **How it works** page in the app explains this with a short example and shows which of your models have a backup source.

- **Limits you can read in a second.** Each Codex account shows its 5-hour and weekly limits. Green means plenty left, amber means it's getting lower, red means it's low or resting.
- **Know when each plan ends.** Each Codex account shows how long its ChatGPT plan stays valid, for example *Valid for 23 days*, and when its next limit comes back.
- **Limits stay current.** Limits refresh by themselves every few minutes. If an account is signed out, deactivated or blocked, its card says so, with **Sign in again** when that fixes it, and requests skip it.
- **Use a limit reset.** When OpenAI gives an account reset cards, press **Use a reset** on its card to refill its limits now.
- **Bedrock keys.** Add a Bedrock key to use Claude models. Only the key is needed: the app sets up the rest and shows the key's balance and end date.
- **Today's numbers.** See tokens, requests and the API value of today's work for every source, plus totals for all of them.
- **New models turn on by themselves.** When an account starts offering a new model, it's added to the list.

## Use it in Claude Code and Codex

![The Integrations screen shows Codex turned on with Auto effort, Claude Code turned off, and the starting model with the number of sources that share it.](.github/media/integrations.png)

- Turn a tool on, and API Army Local points it to a private port on your computer. Turn it off to restore the tool's own settings.
- A tool you turn on stays on after the app restarts or updates, with the same port and key, so open tools keep working.
- Claude Code loads its tools only when it needs them, so each request is smaller. The **Activity** page shows how much of the input came from the provider's cache.
- **Effort** follows your tool on **Auto**. Pick a level to use it for every request from that tool.
- Keep the app running while you work. When you close the window, choose **Keep running in the tray** and your tools keep working. Open the app again from the tray icon or your app menu.
- Change models inside Codex or Claude Code as usual.
- **Sounds.** Hear a sound when a request fails, when your tool finishes a turn, and when a Claude Code session ends. Turn each one on or off, or use your own audio file.

## Private by design

- Your accounts, tokens and keys are encrypted on your device with your system keychain. They are never sent to the license server.
- Requests go straight from your computer to the provider you chose.
- The only request to the license server is the license check. Your CDK is sent only when you activate.

## Updates

API Army Local checks for updates when it starts and again while it stays open. When a new version is out, a window shows what's new. Choose **Update now**, **Later**, or **Skip this version**. Every update is verified with the app's signing key before it installs. You can also choose **Updates** in the app at any time.

## Verify your download

Each release has a `SHA256SUMS` file.

```sh
# Linux
sha256sum -c --ignore-missing SHA256SUMS
```

```powershell
# Windows PowerShell
Get-FileHash .\API-Army-Local-Windows-x64-setup.exe -Algorithm SHA256
```

The Windows installer has no Authenticode signature yet, so SmartScreen may warn you. Choose **More info**, then **Run anyway**.

## Requirements

| System | What you need |
| --- | --- |
| Windows | Windows 10 or 11, 64-bit. The installer adds Microsoft WebView2 if it's missing. |
| Linux | 64-bit Debian, Ubuntu or another distribution with a running Secret Service keychain, such as GNOME Keyring or KWallet. |

## Links

[Download the latest release](https://github.com/borma425/api-army-local/releases/latest) · [All releases](https://github.com/borma425/api-army-local/releases)

This repository holds signed installers and the in-app update feed. The app's source code is private.
