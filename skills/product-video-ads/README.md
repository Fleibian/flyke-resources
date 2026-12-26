# Product video ads: a free skill for AI agents

Turns your app or product into video ads: premium ads, creator-style (UGC) ads, mascot ads and a launch trailer. Your agent collects your logo, screens and colors, shows you the plan, and waits for your OK before it spends anything.

**The skill is free. Generating videos costs Higgsfield credits** from your own Higgsfield account. Your AI agent may need its own paid plan too.

In the video this comes from, the videos were made with Seedance 2.6 and Muse 2. The skill works with whichever video models your Higgsfield account offers.

## Step 1: Install the skill

Unzip first where a step says "folder". The folder is called `product-video-ads`.

| Your agent | What to do |
|---|---|
| **Claude** (web or desktop) | Turn on code execution in Settings, Capabilities. Open Plugins, Add, Upload plugin, and pick [the zip file](https://github.com/Fleibian/flyke-resources/releases/latest/download/product-video-ads.zip). In the older layout: Customize, Skills, Upload a skill. |
| **Claude Code** | Put the folder into `~/.claude/skills/` |
| **OpenAI Codex** | Put the folder into `~/.agents/skills/` |
| **Google Antigravity** | Put the folder into `~/.gemini/config/skills/` |
| **Gemini CLI** | Put the folder into `~/.gemini/skills/`, then check with `/skills list` |

`~` means your home folder. On a Mac, press Cmd+Shift+G in Finder to go to such a path; create the folder if it is missing.

Google replaced Gemini CLI with Antigravity for free and Google One accounts in June 2026. The Gemini chat website and phone app are not covered.

## Step 2: Connect Higgsfield

Follow [references/setup.md](references/setup.md). The address is `https://mcp.higgsfield.ai/mcp`.

## Step 3: Ask

Open your agent in the folder with your product's code or files (or attach the files), then type:

> Use the product-video-ads skill. Make one UGC ad for my product from the files in this folder. Keep it as cheap as possible, and show me the plan and the expected credits before you generate anything.

Want more control? `references/examples/` has five full example prompts: a campaign kickoff and one each for premium, UGC, mascot and trailer videos. Copy one, fill in the [brackets] and paste it to your agent. `references/final-prompts/` shows ten real, finished prompts that were sent to the video model: three premium ads, three mascot ads, three UGC ads and a trailer. There is also one edit prompt that fixed a mistake.

## Good to know

- For a single video the skill takes a short path: fewer questions and a one-screen plan. It still waits for your OK.
- If a creator ad needs several clips, the skill can offer one paid presenter picture so the face stays the same. You approve it first.
- Nothing is generated until you say OK. Read the plan first.
- UGC creators are fictional AI people. Label the videos as AI-generated, and as ads, where the platform or your law requires it.
- Check every video yourself before publishing: screens, logo, text, sound and claims.
- Your reference files are uploaded to Higgsfield. Leave private material out.
- Menus change. If a step does not match, check your agent's help pages.
- These steps follow the official documentation as of December 2026 and were not tried in every agent.
