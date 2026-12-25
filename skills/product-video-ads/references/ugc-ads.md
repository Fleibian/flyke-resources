# UGC (creator-style) ads

Default: three distinct 20–30-second ads, 9:16. Make as many as the user asked for; for one, ask which angle.

## Honesty rules

- Creators are fictional adult AI people. They present the product; they are not customers.
- No invented testimonials, usage history ("I've used this for weeks"), customer results, endorsements, reviews, ratings or user numbers. No unsupported or exaggerated claims.
- Do not base a creator on a real person.
- Remind the user when delivering: label these videos as AI-generated where the platform or local law requires it, and mark them as advertising where required.

## Objective

Believable, engaging ads that feel native to TikTok, Instagram Reels and YouTube Shorts, like a creator casually demonstrating a useful product. Authenticity, relatability, natural delivery and a compelling hook. Each variation tests a different angle, presentation and script.

## A: Problem and solution

Open with a specific frustration the audience recognizes at once. Build relatability before introducing the product, then show how it addresses the problem through a real use case. Conversational, empathetic delivery in a casual everyday setting. Selling point: the relief or improvement.

## B: Product discovery

Energetic, built around an interesting or unexpected aspect: the feeling of discovering something clever, beautiful or surprisingly useful. Lead with curiosity, reveal gradually, show what is different. Enthusiastic but believable. Selling point: uniqueness and appeal.

## C: Feature demonstration

Practical and value-focused, showing one workflow or feature. Open with a clear benefit or result, then show exactly how it is achieved with real product footage. Knowledgeable, straightforward, confident. Selling point: practical value.

## Creator direction

A distinct creator for each ad, suited to the audience, with their own personality, environment, wardrobe and style. Consistent appearance, clothing, setting and voice within an ad. Approachable and comfortable talking to a phone camera.

## Look

Authentic smartphone footage, natural window light, slight handheld movement, realistic skin, small imperfections in the room, natural blinking and expressions, casual clothes, believable surroundings, conversational delivery with pauses and changes of pace, subtle gestures. Avoid polished studio light, perfect skin, exaggerated reactions, artificial enthusiasm and commercial-style delivery.

## Structure (adapt per concept)

| Seconds | Beat |
|---|---|
| 0–3 | A distinct attention-grabbing hook |
| 3–8 | Context, curiosity or problem |
| 8–18 | Real product demonstration |
| 18–25 | Main benefit and explanation |
| End | Natural call to action |

For a shorter video, keep the order and scale the times, leaving 2–3 seconds for the call to action.

## Dialogue

Like a real person talking to their audience: contractions, conversational phrasing, natural sentence lengths. No generic advertising phrases. Every ad has a different script and first sentence. Use supplied scripts where there are any.

## Direction for the prompt

Describe the creator in the prompt. Include the final script word for word, natural pauses, framing and delivery. Ask for synchronized speech and quiet room tone. Plan the real screen recording or product footage as a cutaway while the voice continues. Check lip sync, hands and voice continuity. Verify captions against the spoken words and add them only when needed. If the chosen model cannot speak, say so and offer options before planning.

## Keeping the presenter the same across clips

One continuous generation needs no reference: describe the presenter in the prompt. If an ad needs several clips (the model's limit is shorter than the script, or the presenter returns in another video), a description alone can give a different face each time. Offer these options in the plan:

1. **Shorten the script** so that it fits one clip. No extra generation.
2. **Extend the first clip**, if the chosen model can.
3. **Use one presenter reference image** for every clip, if the chosen model accepts image references. This costs extra credits.

For option 3:

- The image shows a fictional adult who is not based on a real person: neutral expression, front view, head and shoulders, in the clothes, room and light of the ad, with no text or logos.
- Price it with `estimate_image_cost` and list it in the plan as its own step with its own OK. Generate one image.
- Show it and wait for an OK of the face before any video is generated. A new attempt needs a new OK.
- Send the same image with every clip. Also repeat the presenter, clothes, room, light and voice description word for word in every prompt.
- A picture does not fix the voice. Compare the voice between clips, and put a screen recording over the join if it jumps.
- Save it in the ad's folder as `presenter-reference.png` and note it in the reference list.
