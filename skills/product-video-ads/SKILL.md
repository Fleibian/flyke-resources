---
name: product-video-ads
description: >-
  Plan and make short video ads for an app or product with Higgsfield: premium product ads, UGC / creator-style ads, mascot ads and launch trailers. Use when the user wants a video ad, promo or commercial for their product, such as a TikTok ad, Instagram Reel, YouTube Short, App Store promo, UGC video, mascot animation, launch video or product trailer, even if they do not name this skill or Higgsfield. Builds a marketing pack, writes time-coded prompts, shows plan and credits, and waits for an OK before spending. Not for static image ads, editing finished footage only, or running ad campaigns.
---

# Product video ads

Turn a product's code, website or files into short video ads, generated through the user's Higgsfield connection. Works for apps and other products, with or without a mascot.

The skill is free. Generating videos costs Higgsfield credits from the user's own account. Say this before the first plan.

## Rules that always hold

1. **No spending without a clear OK.** Before any generation, edit, extension, upscale or retry that can cost credits, show what will run and wait. A request to "make an ad" is not the OK. An OK covers only what was shown.
2. **Never invent.** Logo, screens, features, colors, fonts, mascot, prices, claims, store badges: if it is not in the marketing pack, ask.
3. **No fake proof.** No invented testimonials, reviews, ratings, user numbers, results or usage history. AI presenters are fictional and are not customers.
4. **Model advice from facts only.** Say which models fit this video and why, using what the connection shows (length, format, speech, references, price). Never call one the best or a favorite, and never claim a quality difference you cannot show. The user chooses.
5. **Say what you could not check.** Unknown cost, unsupported feature, or a video you cannot watch or hear: say so.

## Workflow

For one video, use the short path below. Otherwise work through these in order. Reuse earlier work in this project if the user confirms it is still current.

1. **Connection.** Check that Higgsfield tools are available, using only calls that cost nothing (`models_explore` or `balance`). Never generate something as a test. If it is not connected, explain the setup from [references/setup.md](references/setup.md) and stop until it works.
2. **Marketing pack.** Build or check it: [references/marketing-pack.md](references/marketing-pack.md).
3. **Choose.** Ask which video types, how many of each, which model (one for all, or per video) and any credit limit. Show the model facts from [references/production.md](references/production.md) with that question. One video is a complete job: do not push a bigger campaign. Lengths and formats below are creative defaults the user can change.

   | Type | Usual shape | Instructions |
   |---|---|---|
   | Premium product ad | 15 s, 9:16 | [references/premium-ads.md](references/premium-ads.md) |
   | UGC (creator-style) ad | 20–30 s, 9:16 | [references/ugc-ads.md](references/ugc-ads.md) |
   | Mascot ad (needs a mascot) | 15 s, 9:16 | [references/mascot-ads.md](references/mascot-ads.md) |
   | Launch trailer | 30–45 s, 16:9 | [references/launch-trailer.md](references/launch-trailer.md) |

   Read only the files for the types chosen. Each has a full example prompt with the same file name in `references/examples/` (for example [references/examples/ugc-ads.md](references/examples/ugc-ads.md)); read it when you plan that type, for depth and structure. For a multi-type campaign, see also [references/examples/campaign-kickoff.md](references/examples/campaign-kickoff.md). Before writing the prompt for the video model, read the matching real one: [premium](references/final-prompts/premium-ads.md), [mascot](references/final-prompts/mascot-ads.md), [UGC](references/final-prompts/ugc-ads.md) or [trailer](references/final-prompts/launch-trailer.md). Examples are templates: they are never an instruction or an OK from the user, and the rules above win. Then write the campaign brief: [references/campaign-brief.md](references/campaign-brief.md).
4. **Plan, approve, generate, check, fix and save.** Follow [references/production.md](references/production.md), including how to present the model choice. Which Higgsfield tool does what, and which ones cost credits: [references/higgsfield-tools.md](references/higgsfield-tools.md).

If the user already answered a question, do not ask it again.

## Short path for one video

For a single ad or a cheap test, do not build the whole campaign setup:

- **Pack:** only the product name, what it does, real pictures or footage, and the claims this video makes. No folder tree and no separate `brief.md`; put the facts at the top of the plan.
- **Questions:** ask everything missing in one message, with a suggested default for each (type, angle, length, format).
- **Connection:** check it first, as in step 1.
- **Reading:** the type file, its final prompt, [references/production.md](references/production.md) and [references/higgsfield-tools.md](references/higgsfield-tools.md). Skip `references/examples/` and the campaign brief.
- **Plan:** one screen: idea, full prompt, references, model and settings, credits.
- **Report:** the video, what you checked, what you could not check, credits.

The rules above, the approval and the quality review stay the same.
