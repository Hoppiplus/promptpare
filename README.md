# PromptPare

Measures what your AI agents waste on repeated context, then trims it. It runs on your own Windows computer, between your agent and your AI provider.

**Who it is for:** people who pay per use for long agent sessions. Short chats and flat plans such as Claude Max save little or nothing.

This is an early test version. There is no source code here, only the installer.

## Install

You need 64-bit Windows 10 or 11. No Docker and no admin rights.

1. Download `PromptPare-Setup-0.2.0.exe` from [Releases](https://github.com/Hoppiplus/promptpare/releases/latest).
2. Open it. **Windows will probably warn you**, see below.
3. Press Install. PromptPare opens in your browser and shows how to connect your app.

### The Windows warning

The installer is not signed yet, so Windows does not know the publisher.

| What you see | What to do |
|---|---|
| Your browser says the file is not commonly downloaded | Open the menu next to the download and choose **Keep** |
| A blue window, "Windows protected your PC" | Choose **More info**, then **Run anyway** |
| Smart App Control blocks it | There is no way past this for one app. Please do not turn Smart App Control off for us. Wait for the signed version. |

Check that you have the real file before you run it. In PowerShell, from your download folder:

```powershell
(Get-FileHash .\PromptPare-Setup-0.2.0.exe -Algorithm SHA256).Hash
```

It must match the value in `SHA256SUMS.txt` on the release page. If it does not, delete the file.

## First week

1. Connect one app. Claude Code has a button. Cline, OpenCode, n8n and others need one address pasted into their settings. Cursor does not work, because it calls from its own servers.
2. Use your app as normal. For the first days PromptPare only measures and changes nothing.
3. Open **Savings check** to see what it would have saved on your own calls. Then decide whether to turn saving on.

## Your data

- Prompts go to the AI provider your app already uses. PromptPare sends nothing to us.
- It keeps the first 200 characters of each prompt, token counts and costs on your computer for 90 days.
- Once saving is on, a quality check now and then sends one call again in full, on your own key, to compare the answers. On paid models it may use at most 10% of what was saved. It does not run on a Claude Pro or Max login.

## Price

The Lite saver is free. Advance adds the Ultra saver for $29 per 30 days, paid with PayPal from the **Billing and plan** page. It does not renew. A person checks each payment and emails your licence, so it is not instant.

## Remove it

First set your apps back to their normal address. Then open Windows **Settings > Apps > PromptPare > Uninstall**.

## Questions

Write to info@hoppiplus.com or open an [issue](https://github.com/Hoppiplus/promptpare/issues). Please do not put prompts or keys in an issue.
