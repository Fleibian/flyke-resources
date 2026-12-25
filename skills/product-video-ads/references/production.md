# Production: choose a model, plan, approve, generate, check, save, fix

Applies to every video type. Tool names and what they cost: [higgsfield-tools.md](higgsfield-tools.md).

## Choosing the model

List the video models the user's Higgsfield connection offers now. Do not rely on memory. For each, give only facts you can read from the connection:

- supported lengths, aspect ratios and resolutions
- native sound, including speech
- accepted references (image, video, audio)
- editing and extension options
- current credit cost for this video from `estimate_video_cost` ("not shown" if it gives none)

Then help the user decide. Sort the models into "fits this video" and "does not fit", with the reason in a few words ("does 30 s with speech", "stops at 10 s", "takes no video references"). Show the ones that fit in alphabetical order, at most five; if more fit, ask what matters most (length, format, sound, budget). No "best", no quality ranking.

If the user asks you to pick, name one that fits, give the factual reason (for example the only one with speech at this length, or the lowest quoted price among those that fit), and put it in the plan for their OK. If several fit equally, say so.

No video type is tied to a model. Adapt each prompt to what the chosen model accepts. If the connection does not show whether a model can do something, say "not shown" and do not assume it. Never silently substitute a model.

If the chosen model cannot do the length, format or sound a video needs, say so before planning and offer options: a shorter or different format, the model's extension feature, separate segments joined in an editor, or another model. The user chooses.

## Editing

Some videos need the original screens, footage, logo or text placed over the generated video, or segments joined. Check now whether you have a video editing tool: ffmpeg on the user's machine, or `sandbox_exec` in Higgsfield. If not, say what the user would have to add in an editor, before they approve.

## Plan, then wait

Show, for each video:

1. Concept and angle
2. The exact prompt that will be sent
3. References (file names)
4. Model and settings (length, aspect ratio, resolution, sound)
5. Second-by-second timing
6. Expected credits, per video and in total. Get the figure from `estimate_video_cost`. If there is none, write "unknown". Keep estimates separate from confirmed charges.

Then ask for a clear OK and stop. Apply corrections and show the changed parts again. If the prompt, references, model, settings, count or price change after the OK, ask again. Include every charge you know of (extensions, segments, sound, editing, upscaling).

**Unknown cost:** say so plainly and ask whether to go ahead anyway. If the user set a credit limit and you cannot tell that a job stays within it, do not run it. Suggest they check the price in Higgsfield.

**"As cheap as possible":** plan one video and one generation. Compare only prices you can see. A shorter or lower-resolution video is not automatically cheaper.

Track credits and respect the user's limit. Take real charges from `transactions`, not from the estimate. The available balance is not a spending target. Do not assume free or unlimited offers on the user's plan apply to generations started by an agent.

## Writing the prompt

One time-coded prompt per output: actions, camera movement, transitions, audio cues and the final frame. A change of shot does not need a separate generation. Adapt the wording to what the chosen model accepts. Reuse a script or prompt the user supplied and fill in only what is missing.

The files in `examples/` are briefs for the agent. Do not send one to the video model as it is: use it to write the time-coded prompt.

The files in `final-prompts/` show what a finished prompt looks like. Match that level of detail:

1. Format, length, look, and what the look must not be
2. Character or presenter, described exactly, with what never changes
3. Place and framing
4. Time-coded beats without gaps, up to the last second, with pauses and cuts
5. Camera
6. Sound, tied to exact seconds
7. What to avoid

Where a real screen, logo, badge or headline must appear, ask for an empty place instead: a blank screen facing the camera, a plain flat color frame, or calm empty space. Add the original in the edit. This needs a video editing tool: say so in the plan. If there is none, agree with the user how the empty places will be filled before generating.

## Generating

- Aim for one initial generation per video.
- If a job is slow, times out or returns an error, check its status (`jobs_wait`) and the account history (`show_generations`) first. Do not submit again blind: that can charge twice. If you cannot check, ask the user to look in Higgsfield first.

## Quality review

Check the returned video before doing anything else. Keep a successful result as delivered.

- playback, duration, sound, clipping
- brand accuracy: logo, type, colors, badges, product screens
- the opening hook on a phone-sized screen
- key content clear of the edges and of the target platform's buttons and captions
- made-up lettering or logos on props and clothes
- artifacts, hands, faces, lip sync, character consistency

Inspect frames and sound as far as your tools allow: extract a frame about every second, plus the frames around each cut, with ffmpeg or `sandbox_exec`, and look at them. `video_analysis_create` can check too, but it costs credits, so ask first. Tell the user what you could not watch or hear and ask them to check it.

## Fixing

Fix only what is wrong. In this order:

1. Cover or cut away with the original asset (screens, logo, type, badge), or add corrected captions. This needs a video editing tool; say if you have none.
2. A targeted edit of the failed moment, where Higgsfield supports it. Send only the affected clip if possible, list exactly what to change, and say what must stay the same. Example: the edit prompt in [final-prompts/premium-ads.md](final-prompts/premium-ads.md).
3. A full retry, only if needed.

Before any paid fix, say what is wrong, what you would change and the expected credits, then wait for a new OK. No separate assembly pass if the video already meets the brief.

## Saving

```
videos/
  premium-ads/A-design/ ...
  ugc-ads/A-problem-solution/ ...
  mascot-ads/A-visual-comedy/ ...
  launch-trailer/
  report.md
```

Each video folder holds the reference list, final prompt, settings, returned video, corrections and credit log. Name files by type, number and angle (for example `ugc-01-problem-solution.mp4`). Never overwrite an earlier version; add `-v2`. If you cannot save files where you run, give the asset links and intended file names, and put the prompts and credit log in the chat.

## Report

After a batch, show the videos and compare them: concept, opening hook, selling point, model, generations, retries, credits per video and in total (unknown stays unknown). If there are several, say which you would publish first and why, as a creative judgment about the videos, not about the models. Then stop: do not start the next batch unasked.
