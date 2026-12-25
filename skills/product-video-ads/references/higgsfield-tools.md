# Higgsfield tools for this skill

Tool names as of December 2026, from the tools' own descriptions. Your client may show a prefix before the name. If a tool is missing or behaves differently, trust the live connection, look for a similar tool, and say what you could not do. "Costs credits" always means: plan, price, OK first.

## Look and price

| Tool | Use | Credits |
|---|---|---|
| `models_explore` | `list` with type `video` shows a shortlist, `search` finds more, `get` shows one model's lengths, formats, references and options | no |
| `balance` | Available credits and plan | no |
| `estimate_video_cost`, `estimate_image_cost` | Price of an exact request, without starting it. Quote the full number of videos with `count`; do not multiply yourself | no |
| `editing_room_get_prices` | Prices of paid Editing Room edits | no |
| `transactions` | What was really charged or refunded | no |

## Make

| Tool | Use | Credits |
|---|---|---|
| `media_upload`, then PUT the file, then `media_confirm` | Upload references. If you cannot read the file: `media_upload_widget`. For a web address: `media_import_url` | uploads the user's files: name them and get an OK |
| `generate_video` | One video | **yes** |
| `generate_image` | Only for an approved presenter reference | **yes** |
| `jobs_wait` | Wait for a job and get the result | no |
| `show_generations` | Account history, including unfinished jobs | no |

## Check, edit, finish

| Tool | Use | Credits |
|---|---|---|
| `sandbox_exec` | A cloud computer with ffmpeg and ImageMagick: extract frames to look at, place a real screen recording or logo over a blank screen, cut, join, add captions, check loudness | no price shown |
| `editing_room_render_timeline` | Join clips into one MP4 | no, per its description |
| `video_analysis_create` | Description or artifact check of a video (`precision` mode for artifacts) | **yes** |
| `upscale_video` | Higher resolution. It has no price preview, so the cost is unknown beforehand | **yes** |

Local tools such as ffmpeg on the user's machine work as well for editing.

## Before you call `generate_video`

1. **Name the chosen model.** Without a model, the server uses its own default (`auto`). Send the id of the model the user approved.
2. **Check that nothing was changed.** An unsupported length is moved to the nearest allowed value instead of being refused. Compare length, format and resolution with `models_explore` `get` before the plan, and read `adjustments` in every answer. If something differs from what was approved, tell the user. Before generating, that needs a new OK.
3. **Generate what was priced.** A quote returns a `quote_ref`. Passing it as `params: {"ref": "<quote_ref>"}` runs exactly the quoted request.
4. **Quotes and references.** A quote accepts uploaded references only. Quote without them for the plan and say so, or ask for an OK to upload first. If the price changes once the references are in, ask again.
5. **Free or unlimited offers.** If the answer is `unlim_choice`, nothing was started: ask the user whether to use their allowance or credits. Never choose for them.
6. **After a timeout, do not send again.** Look with `jobs_wait` or `show_generations` first.

## Higgsfield's own workflows

`get_preset_instructions` loads ready-made workflows, for example `video-montage` (joining, music, captions) or `ugc-video`. Reading one costs nothing. Use one if the user asks for it or it solves an editing step. The rules in `SKILL.md` still apply, above all the OK before spending.
