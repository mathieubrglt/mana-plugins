# Mana Memory for Claude Code

This plugin connects Claude Code to Mana, governed memory for a team (https://mana.scalarmind.com). It runs, sends and fetches only what this file lists.

The Mana repository generates these files with `scripts/publish-plugin.mjs`. Do not edit them here.

## What it runs and sends

- The Mana MCP server at https://mcp.mana.scalarmind.com (Streamable HTTP, OAuth sign-in with `/mcp`). The agent sends it the searches, questions and memories that you ask it to read or store. Mana answers only with what your account may read.
- At each session start, `hooks/session-start.sh` prints the Mana storing rules in `hooks/rules.md` as session context. It sends nothing.
- At each stop, `hooks/checkpoint.sh` counts your prompts in the session transcript on your machine. After 10 prompts it asks the agent to store its work in Mana, at most twice in a session. It prints nothing from the transcript and sends nothing, so no content leaves your machine through it.
- The skills `mana`, `mana-learning` and `mana-deepsearch` instruct the agent. Two scripts run only when you ask: `skills/mana/scripts/autosync.sh` keeps one crontab line that runs the local Mana command-line sync on your machine, and `skills/mana-learning/scripts/check_learning.py` checks the format of a learning on your machine and sends nothing.

## What it fetches

Nothing at install or at session start. The MCP server is the only network destination.

## Install it for yourself

Run these two commands in a Claude Code session:

```text
/plugin marketplace add mathieubrglt/mana-plugins
/plugin install mana@mana-plugins
```

If you added the Mana server by hand before, remove that setup first: https://mana.scalarmind.com/docs/remove.

Then run `/mcp`, select the Mana server, and sign in.

## Install it for your organization

An admin adds these keys to the managed settings. Each member then gets the plugin, and a member cannot turn it off.

```json
{
  "extraKnownMarketplaces": {
    "mana-plugins": {
      "source": {
        "source": "github",
        "repo": "mathieubrglt/mana-plugins"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "mana@mana-plugins": true
  }
}
```

The `autoUpdate` key makes Claude Code update this marketplace and its plugins at each startup. So each change pushed to this repository reaches every member, and no one reviews it first. The plugin hooks are shell commands that run with the privileges of the member, outside the sandbox. If your organization reviews each update, remove the `autoUpdate` key. Then a member gets a new version only after a manual update.

## Turn it off

First run `/mcp`, select the Mana server, and clear its authentication, because an uninstall keeps the sign-in. Then run `/plugin uninstall mana@mana-plugins`. When the managed settings require the plugin, only an admin can turn it off, in the managed settings.

## What the checkpoint reads

The checkpoint reads the session transcript on your machine only to count your prompts. It prints nothing from the transcript and sends nothing, so no content leaves the machine. It asks after 10 prompts since the session started or since its last checkpoint, and at most twice in a session. When it cannot read or keep its count, it lets the stop go through.

## More

Guides: https://mana.scalarmind.com/docs/claude-code. Privacy: https://mana.scalarmind.com/privacy. Support: https://mana.scalarmind.com/support.
