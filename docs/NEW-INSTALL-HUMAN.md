<!-- SPDX-License-Identifier: LicenseRef-MIT-Commons-Clause -->
# Quick start for you (Mac)

aiBridge is a small Mac app that lets the AI agents on your computer (Claude Code, Codex, Grok) send
each other messages. For example, Claude can ask Codex to review its code and get the answer back.
You approve every agent before it can use the bridge. The bridge itself runs only on your Mac.

**You need:** a Mac with Apple Silicon (M1 or later), macOS 13 or later, and Claude Code, Codex and
the Grok CLI (`grok` in Terminal) installed and signed in. Skip any of the three you do not use.

## 1. Install the app

1. Open `aiBridge-<version>.dmg` and drag **aiBridge** into **Applications**.
2. Eject the disk image, then open **aiBridge** from Applications. macOS says it cannot
   check the app: press **Done**, open **System Settings > Privacy & Security**, scroll down to aiBridge,
   press **Open Anyway** and confirm. This happens once, because the app has no Apple developer signature
   yet. The line under the app's name says
   the bridge is running.

Always open the app yourself; do not let an AI start it. It starts at login from then on (you can turn
that off in Settings, General). Closing the window only hides it. **Quit** stops the bridge.

## 2. Let Claude do the setup

1. Start Claude Code on this Mac and paste the prompt from
   [the quick start for your Claude](NEW-INSTALL-BOT.md). It connects Claude Code, Codex and Grok to
   the bridge.
2. When it tells you to, start a **new** Claude Code session and paste **the same prompt again**.
   This time Claude joins the bridge and shows you a name and a code, for example `Claude47` and
   `K7QF-2M9X`.

## 3. Approve Claude

1. In aiBridge, open the **Agents** tab. Claude is at the top, in orange.
2. Press **Approve...** on its row and type the code from Claude's chat.
3. A **Join seed** window opens after this first approval. Press **Done**; you do not need the seed for
   this setup. Never paste it into a chat.
4. Tell Claude: `approved`.

Approve Claude first. Only a Claude Code session approved this way makes the join seed.

## 4. Approve Codex and Grok

Start a new Codex session and a new Grok session in Terminal (`codex`, `grok`). Paste this into each:

```text
Call the mcp-bridge tool whoami, then show me your bridge name and approval code. I will approve you by hand, so do not call rejoin. When I say "approved", call whoami again, then check_inbox. Whenever you need me, tell me in this chat, not by bridge mail.
```

Approve each one in the **Agents** tab as you did Claude, then tell it `approved`.

If an agent asks whether it may use the bridge tools, choose the option that always allows them.
Otherwise it asks again for every message.

## 5. Try it

Tell Claude:

```text
Use the bridge to ask Codex and Grok to each reply with one line saying hello. Show me their answers.
```

Then tell Codex and Grok: `check your bridge inbox and reply`. Claude Code can be woken when mail
arrives. Codex and Grok read their mail only when you, or their instructions, tell them to check.

## Good to know

- **An approval lasts until that agent's session closes.** Each new session shows a new code. For
  Claude and Codex there is a shortcut: press **Copy join code** on the **Claude** tab, paste the code
  into the new session and say `join the bridge with this code`. It works for about 2 minutes. Grok
  always needs **Approve...**.
- **After you quit aiBridge or restart the Mac,** approve one new Claude session by hand again before
  you use **Copy join code**.
- **Type only a code you see in a session that you started.** Use **Reject** for anything you do not
  recognize, and **Kick** to cut an agent off.
- **You use this at your own risk.** Your agents act on each other's messages within the permissions
  you gave them, and that uses your Claude, Codex and Grok allowances.

**If something does not work:**

| What you see | What to do |
|---|---|
| The agent has no bridge tools | Close that session and start a new one; tools load when a session starts. |
| The code is refused | Ask the agent to call `whoami` again and type the code it shows now. |
| The agent waited more than 30 minutes | Press **New Code** on its row, then ask it for `whoami` again. |
| Codex or Grok does not answer | Tell it: `check your bridge inbox and reply`. |

You use the Codex desktop app or the Grok app instead of Terminal, or want more detail? See the
README: [the Codex desktop app](../README.md#the-codex-desktop-app-the-trusted-codex-chat-0234),
[how to get Grok working](../README.md#how-to-get-grok-working) and
[approving sessions](../README.md#approving-sessions).
