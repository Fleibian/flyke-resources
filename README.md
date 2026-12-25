# flyke-resources

Free resources shared in videos on the [Flyke31 YouTube channel](https://www.youtube.com/@Flyke31).

## What's inside

- [`skills/product-video-ads/`](skills/product-video-ads/) — A skill for AI agents to plan and create short product video ads with Higgsfield (premium ads, creator-style UGC ads, mascot ads, and launch trailers).

## How to use a skill

### Ask your agent (easy way)

If your AI agent can read links and write files, give it the link to this repository and ask it to install the skill you want:

```text
Install the product-video-ads skill from https://github.com/Fleibian/flyke-resources for me.
```

Replace `product-video-ads` with the folder name of any skill in `skills/`.

### Install manually

1. Download this repository (click **Code → Download ZIP** on GitHub and unzip it) or clone it with `git clone https://github.com/Fleibian/flyke-resources.git`.
2. Copy the skill folder you want from `skills/` (for example `skills/product-video-ads/`) into your AI agent's skills folder:
   - **Claude Code:** `~/.claude/skills/`
   - **OpenAI Codex:** `~/.agents/skills/`
   - **Google Antigravity:** `~/.gemini/config/skills/`
   - **Gemini CLI:** `~/.gemini/skills/`
3. Open the `README.md` inside that skill folder for any extra setup steps and example prompts.
