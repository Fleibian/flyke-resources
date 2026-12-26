# flyke-resources

Free resources shared in videos on the [Flyke31 YouTube channel](https://www.youtube.com/@Flyke31).

## What's inside

- [`skills/product-video-ads/`](skills/product-video-ads/) — A skill for AI agents to plan and create short product video ads with Higgsfield (premium ads, creator-style UGC ads, mascot ads, and launch trailers). Download [`product-video-ads.zip`](https://github.com/Fleibian/flyke-resources/releases/latest/download/product-video-ads.zip).

## How to use a skill

### Ask your agent (easy way)

If your AI agent can read links and write files, give it the link to this repository and ask it to install the skill you want:

```text
Install the product-video-ads skill from https://github.com/Fleibian/flyke-resources for me.
```

Replace `product-video-ads` with the folder name of any skill in `skills/`.

### Install manually

1. Download the skill zip directly (for example [`product-video-ads.zip`](https://github.com/Fleibian/flyke-resources/releases/latest/download/product-video-ads.zip)), or download the whole repository with **Code → Download ZIP** / `git clone https://github.com/Fleibian/flyke-resources.git`.
2. For **Claude** (web or desktop), upload the skill zip file directly as described in the skill's `README.md`. For other agents, unzip it and copy the skill folder (for example `product-video-ads/`) into your AI agent's skills folder:
   - **Claude Code:** `~/.claude/skills/`
   - **OpenAI Codex:** `~/.agents/skills/`
   - **Google Antigravity:** `~/.gemini/config/skills/`
   - **Gemini CLI:** `~/.gemini/skills/`
3. Open the `README.md` inside that skill folder for any extra setup steps and example prompts.

## License

Licensed under the [MIT License](LICENSE).
