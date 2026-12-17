# How to install Side Chat

Side Chat is a small Mac app. Highlight text anywhere, press a hotkey, and ask a side question about it in a pop-up chat.

**You need:** a Mac with macOS 13 or later. Apple Silicon and Intel Macs both work.

There are two ways to install it. **Option 1 is the easiest** and shows no security warning.

---

## Option 1: one line in Terminal (recommended)

1. Open **Terminal**. Press <kbd>⌘</kbd> <kbd>Space</kbd>, type `Terminal`, and press <kbd>Return</kbd>.
2. Copy this line, paste it into Terminal, and press <kbd>Return</kbd>:

   ```bash
   curl -fsSL https://github.com/roderichlee/side-chat-updates/releases/latest/download/install.sh | bash
   ```

3. Wait a few seconds. Side Chat downloads, checks that the download wasn't tampered with, moves itself into **Applications** and opens.

That's it. Skip to [First launch](#first-launch).

> **Why no warning?** macOS checks apps that a browser, AirDrop or Messages marked as downloaded from the internet. This installer downloads with `curl`, which doesn't add that mark. It checks the file's SHA-256 fingerprint instead, so a changed file is refused.

---

## Option 2: download the disk image

1. Go to the [latest release](https://github.com/roderichlee/side-chat-updates/releases/latest) and download **Side-Chat-x.x.x.dmg** (under **Assets**).
2. Open the downloaded file.
3. Drag **Side Chat** onto the **Applications** folder.
4. Open **Side Chat** from your Applications folder.

The first time, macOS will most likely stop it with a message like this:

> **"Side Chat" Not Opened**
> Apple could not verify "Side Chat" is free of malware that may harm your Mac or compromise your privacy.

This is expected. macOS shows it for any app that hasn't been through Apple's paid review, called notarization, and Side Chat hasn't been yet. You allow it once:

### Allow it once (macOS 15 Sequoia and later)

1. Click **Done**. Don't click Move to Trash.
2. Open **System Settings** → **Privacy & Security**.
3. Scroll down to the **Security** section. You'll see *"Side Chat" was blocked to protect your Mac.*
4. Click **Open Anyway**, then confirm with your password or Touch ID.
5. Open Side Chat again and click **Open Anyway** once more.

The **Open Anyway** button only appears for about an hour after you tried to open the app. If you don't see it, open Side Chat again, then go back to Privacy & Security.

### Allow it once (macOS 13 Ventura or 14 Sonoma)

1. In Finder, open **Applications**.
2. Hold <kbd>Control</kbd> and click **Side Chat**, then choose **Open**.
3. Click **Open** in the message that appears.

### If neither works

Paste this into Terminal and press <kbd>Return</kbd>. It removes the "downloaded from the internet" mark from Side Chat only:

```bash
xattr -dr com.apple.quarantine "/Applications/Side Chat.app"
```

Then open Side Chat again. You only do this once; updates install without a warning.

---

## First launch

A short welcome guide walks you through three things.

1. **Two permissions.**
   - **Accessibility** (needed). Lets Side Chat copy the text you highlight.
   - **Screen Recording** (optional). Lets it include a screenshot of the window you're reading. Turn screenshots off and it never asks.

   Each one opens System Settings. Switch **Side Chat** on there, then come back. If macOS asks you to quit and reopen Side Chat, do that.
2. **Connecting an AI.** Sign in with ChatGPT (uses your Plus or Pro plan), sign in with OpenRouter, or paste an Anthropic, OpenAI or Google Gemini API key. Keys stay in your Mac's Keychain.

   **No API key?** Click that button in the guide. It walks you through getting a free Google Gemini key: open Google AI Studio, click **Create API key**, copy it and paste it into Side Chat. On macOS 26 or later with Apple Intelligence, you can also pick Apple's free on-device model.
3. **Choosing your hotkey.** The default is <kbd>⌃</kbd> <kbd>⇧</kbd> <kbd>Space</kbd>.

Then try it: highlight a sentence anywhere, press your hotkey, and ask a question. Side Chat lives in the menu bar at the top of the screen (a chat-bubbles icon), not in the Dock.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| **"Apple could not verify…" or "can't be opened"** | See [Allow it once](#allow-it-once-macos-15-sequoia-and-later) above, or use Option 1. |
| **"Side Chat is damaged and can't be opened"** | Run the `xattr` line from [If neither works](#if-neither-works), then open it again. |
| **Nothing happens when I press the hotkey** | Check **System Settings → Privacy & Security → Accessibility**: Side Chat must be on. If it's already on, switch it off and on again, then quit and reopen Side Chat. Another app may also use the same hotkey; pick a different one in Side Chat's Settings. |
| **The pop-up opens but has no screenshot** | Turn on Side Chat in **System Settings → Privacy & Security → Screen & System Audio Recording**, then quit and reopen it. |
| **The pop-up opens on a different desktop** | Update to 0.6.1 or later (**Check for Updates…** in the menu bar menu). It now opens on whichever desktop you're on. |
| **I can't find the app after installing** | Look for its chat-bubbles icon in the menu bar at the top of the screen. It doesn't stay in the Dock. |
| **"zsh: command not found: curl"** | Very unusual on a Mac. Use Option 2 instead. |

---

## Updating

Side Chat updates itself. It checks for new versions about every 6 hours, or choose **Check for Updates…** from its menu bar menu. Every update is signed, and Side Chat refuses any update that isn't.

## Uninstalling

1. Quit Side Chat from its menu bar icon.
2. Drag **Side Chat** from Applications to the Trash.
3. To remove its settings too, delete the folder `~/Library/Application Support/com.roderich.sidechat`. In Finder, press <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>G</kbd> and paste that path.

---

<sub>Side Chat isn't affiliated with Anthropic, OpenAI or Google. [Back to the main page](README.md)</sub>
