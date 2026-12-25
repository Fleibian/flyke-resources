# Final video prompts: premium product ads

Real prompts that were sent to the video model for Hammy, an indoor cycling app, copied unchanged. Learn from the structure and level of detail. Do not reuse the concepts, bikes, workout chart or colors for another product, and do not treat these as a request or an OK to spend. The rules in `SKILL.md` win.

Settings used: Seedance 2.6, 15 seconds, 9:16, 1080p, with sound, high bitrate, one reference image each. This records what was done; it is not a model recommendation.

## What to copy

- **One idea per ad**, carried by one recurring element: blocks clicking into place (A), a line of light that goes from shaking to flat (B), a training session drawn as light on a wall (C).
- **One reference image with one stated job:** "use the reference for the blocks only", "for colour only". The prompt also describes in words what the reference shows.
- **A locked-off phone shot for the real recording:** straight on, upright, fully in frame, not moving, display blank in one flat color. Only the light or background moves. It lasts 7 seconds in A, and 4.5 plus 3.5 seconds with identical framing in B.
- **Empty space for the headline** at the top of the frame, and a flat brand-color frame for the last 2 seconds for logo and call to action.
- **Physical detail instead of praise:** materials, light direction, gaps, how a movement stops. Not "beautiful" or "stunning".
- **A tempo for A and B** (96 and 120 bpm), with clicks and cuts placed on exact seconds.
- **"Unbranded" props and an avoid list.** This is not a guarantee: the model still put made-up lettering on the bike in B, so check every prop.

## A: Design

Reference image: the workout chart from the app.

```text
Premium consumer technology commercial, vertical 9:16, 15 seconds. A bright pale blue-white studio (#EDF4FF) with a seamless backdrop, one large soft key light from the upper left, long soft shadows and a lot of empty space. Satin-matte physical objects with precise tolerances. Slow, motion-controlled camera. There is no text anywhere in the picture.

The reference image shows one exact row of seven solid blocks, left to right: a blue block with a sloping top, a narrow blue block, a wide tall yellow block, a short grey block, a second wide tall yellow block, a short grey block, a slightly shorter grey block. Keep that order, those proportions and those colours. Use the reference for the blocks only.

0.0-2.0s: Extreme macro, low angle, shallow focus. The first wide yellow block lowers the last centimetre and seats itself between its neighbours with a hairline gap. A soft, precise click exactly as it lands at 0.6s. The second yellow block seats itself at 1.2s with a matching click. A highlight glides along the edges.

2.0-4.0s: One continuous move. The camera rises and eases back until the whole row stands centred on the pale floor. At 3.0s the row sinks smoothly into the floor and a slim smartphone rises from the same line, upright, facing the camera.

4.0-11.0s: The camera is locked off and perfectly still, straight on. The phone stands upright and centred, perfectly vertical, completely inside the frame, about two thirds of the frame height, set slightly low so the top quarter of the frame is empty backdrop. Slim even black bezel, dark metal edge, rounded corners. Its display is switched on but completely blank: one flat, even, pale grey-white (#EFEFF4) from edge to edge, with no interface, no icons, no text and no camera cut-out. The phone does not move at all. Only the light moves: a soft band of daylight travels slowly across the backdrop behind it.

11.0-13.0s: The camera stays still. The phone turns smoothly around its vertical axis to a three-quarter angle, showing its thin polished edge, and comes to rest with a cushioned stop. The display stays blank.

13.0-15.0s: The phone glides down out of the frame while the backdrop turns evenly into one flat solid blue (#1E6FE0). The blue field is empty and holds still until the last frame.

Sound: minimal, warm electric piano and a soft low pulse at 96 bpm. The block clicks sit on the beat. A quiet felt-soft tick at 4.0s, 6.0s, 8.0s and 10.0s. One warm resolved chord at 13.0s that rings out to the end. No voice and no singing.

Avoid: text, letters, numbers, logos, people, hands, graphics on the display, lens flares, particles, a second phone, camera shake.
```

## B: Functionality

Reference image: a navy color sample, used for color only.

```text
Premium product commercial, vertical 9:16, 15 seconds, energetic and rhythmic at 120 bpm. Every cut lands exactly on the beat. A dark navy studio in the colours of the reference image (deep navy background, slightly lighter navy planes), hard cool rim light, clean blacks, crisp detail. An unbranded black road bike stands on an unbranded black indoor smart trainer. The recurring element is one thin horizontal line of sky-blue light (#3C8BFA). There is no text anywhere in the picture. Use the reference image for colour only.

0.0-2.0s: Hook. Four macro shots of half a second each. First: a chainring lurches forward and hesitates. Second: the chain whips and slackens. Third: the line of light thrashes up and down like an unstable signal. Fourth: a cycling shoe stamps unevenly on the pedal.

2.0-3.5s: A slim smartphone slides down into a slim black stand in front of the dark studio and seats itself with a firm magnetic click at 2.5s. The camera settles straight on and locks.

3.5-8.0s: The camera is locked off and perfectly still, straight on. The phone stands upright and centred, perfectly vertical, completely inside the frame, about two thirds of the frame height, set slightly low so the top quarter of the frame is empty navy. Slim even black bezel, dark metal edge, rounded corners. Its display is switched on but completely blank: one flat, even, pale grey-white (#EFEFF4) from edge to edge, with no interface, no icons, no text and no camera cut-out. The phone does not move at all. Behind it the line of light crosses the full width of the frame and is still thrashing up and down. At exactly 5.0s, on a deep clean bass hit, the line snaps perfectly flat and stays flat. After that a soft pulse of light runs along the flat line on every beat.

8.0-9.5s: Three macro shots of half a second each, the same subjects as the opening, now perfectly smooth: the chainring turning evenly, the chain running taut and steady, the shoe drawing a clean circle. The flat blue line runs behind each one.

9.5-13.0s: Cut back to exactly the same locked-off phone shot as before, identical framing, display still blank, line perfectly flat, soft pulses on the beat.

13.0-15.0s: The flat line widens upwards and downwards until it fills the frame with one flat solid blue (#1E6FE0). The blue field is empty and holds still until the last frame.

Sound: tight electronic percussion and muted bass at 120 bpm with real chain, freewheel and trainer sounds. Tense and uneven until 5.0s, then locked, steady and satisfying. One deep resolved note at 13.0s that rings out to the end. No voice and no singing.

Avoid: text, letters, numbers, logos, brand names, faces, graphics on the display, lens flares, particles, sparks, a second phone, camera shake in the phone shots.
```

### Edit prompt for B

The model had put made-up lettering on the bike. Only a 4-second clip of the bike shots was sent back, with this prompt. What to copy: list every place to fix, say what it should become, then say "Change nothing else" and name what must stay the same. A paid edit needs its own OK.

```text
Edit the reference video. Remove every letter, number, word, logo, stripe and graphic marking from the bicycle: the lettering on the crank arms, the lettering around the centre cap of the crank, the small print on the chainrings, the lettering on the front derailleur, the stripes and lettering on the frame tubes, and any print on the tyres, chain and shoes. Those surfaces become plain, unmarked matte or gloss black with the same material, highlights and shadows. Change nothing else. Keep the same four shots, the same cuts at the same moments, the same camera framing, the same speed and position of the chainring, chain, crank, shoes and legs in every frame, the same navy background, the same sky-blue line of light and the same lighting. Add no new text or markings.
```

## C: Emotion

Reference image: the same workout chart as in A.

```text
Cinematic commercial, vertical 9:16, 15 seconds, one quiet emotional idea: a training session felt as light. Early winter evening in a dark, bare room with one tall window and one long plain wall. A fictional adult woman in her thirties rides an unbranded black road bike on an unbranded indoor trainer. Plain dark cycling kit without logos, hair tied back, seen mostly in profile and half silhouette. 35mm film look, soft contrast, fine haze, real texture. Slow, controlled camera. There is no text anywhere in the picture.

The reference image gives the shapes and colours of the light on the wall, left to right: a blue block with a sloping top, a narrow blue block, a wide tall yellow block, a short grey block, a second wide tall yellow block, a short grey block, a slightly shorter grey block. The light looks like real projected light on plaster with clean edges, not like a screen or a hologram.

0.0-2.0s: Near darkness, sleet against the window, wind. Extreme close-up of a cycling shoe hovering over a pedal, then pressing down and clipping in with one sharp clean click at 1.0s. On the click the wind and sleet cut to silence and a thin edge of cold blue light opens on the wall behind.

2.0-5.0s: Medium shot in profile. She starts to pedal. A block of blue light with a sloping top rises on the wall behind her in step with her pedal stroke. The camera pushes in slowly. One calm breath and the low hum of the trainer.

5.0-9.0s: A wide, tall block of warm golden-yellow light slides in silently and covers the wall and the rider, like sun through a tall doorway. Her face is calm and focused, breathing evenly, working hard without strain. The camera arcs slowly by about ten degrees. The upper quarter of the frame stays simple and empty.

9.0-11.5s: The reveal. A wide shot, the camera gliding back. The whole long dark wall is visible and the light has drawn the complete row of seven blocks from the reference image. The rider is small in front of it, pedalling steadily.

11.5-13.0s: Cut to a locked-off close shot of a slim smartphone in a black handlebar mount, straight on, upright, perfectly vertical, centred, completely inside the frame, about 60 percent of the frame height. Warm golden light on the handlebar around it. Its display is switched on but completely blank: one flat, even, pale grey-white (#EFEFF4) from edge to edge, with no interface, no icons, no text and no camera cut-out. The phone does not move.

13.0-15.0s: The room dims smoothly into one flat solid blue (#1E6FE0). The blue field is empty and holds still until the last frame.

Sound: wind and sleet, then the click, then near silence. A low trainer hum and slow breathing. A single soft synth pad grows with the golden light and a gentle piano phrase enters at 9.0s. One warm resolved chord at 13.0s that rings out to the end. No voice and no singing.

Avoid: text, letters, numbers, logos, brand names, graphics on the display, holograms, lens flares, sparks, exaggerated effort, a second person, a second phone.
```
