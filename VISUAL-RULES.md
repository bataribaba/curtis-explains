# Visual rules for Curtis videos

Rules taken from a direct review by a team that runs a 100k-view Roblox town explainer series (2026-12-09). Only the parts that fit Curtis are kept. Their branding, hook line, sound signature and outro are theirs and stay out of Curtis.

These add to the `roblox-story-videos` skill. Where the two disagree on pacing, the skill wins: Curtis tells faster first-person stories (a new shot every 1.3 to 2 s), and the review was written for a calmer explainer (2.5 to 4 s per shot).

## The first second

- A character and the title or rule object on screen from frame 1. Never open on a far-away wide shot with tiny characters.
- Characters move toward the camera in the opening shot.
- The first line creates a question or stakes, not a plain introduction. Bad: "In this town, I'm a kid." Good: a rule with a cost.

## Every line is a visible action

- Each sentence is something a character does on screen: walks, grabs, gets blocked, cries. Never a character standing still while the narrator explains.
- Faces carry the story: blink, look around, change expression (happy, shocked, smug, sad with tears).
- Townsfolk react to every punchline or big moment: gasp, laugh, cheer, shrug.
- The town stays on screen, even in close or abstract scenes, so a viewer knows the series from one frame.

## Shots

- About one shot per sentence, with slow pushes or tracking rather than static frames.
- Close-ups only for punchlines, key words and emotional turns. If everything is a close-up, nothing lands.
- Too many fast cuts in a row is hard to follow. Fast is fine; chaotic is not.

## Text on screen

- Captions one word (or 1 to 3 words) at a time, near the lower middle, important words in color.
- Floating labels over characters are short and never overlap a caption, a counter or a card.
- Check every frame where a counter, a label and a caption could stack. Overlapping text was one of the biggest problems in the reviewed video.
- Keep the bottom 20% of the frame clear of anything important. TikTok's caption covers it.

## Don't spoil your own twist

- If the story has a test, a reveal or a hidden detail, let the viewer fail it first. Show it in the background, unlabelled, then reveal it ("did you see it?") with a rewind.
- Comments like "I MISSED IT" drive reach. A close-up of the secret in the first seconds kills them.

## Story density

- A joke or a turn roughly every 5 seconds, all the way to the end. In the reviewed video the jokes stopped after second 20 and it turned into flashcards.
- 2 to 4 ideas per video, each acted out by the characters. A list of definitions loses people.
- Ending on the same line the video opens with makes people rewatch (the loop).
- A running counter on screen gives the eye something to track and helps watch time. Place it where it never covers other text.

## Sound

- Every video has a music bed: about 40% under the narrator while they talk, back up in the gaps, faded out over the last 2 s. The render kit's `compose.py` does this automatically; set `"music"` in plan.json and put the track in `source/music/`.
- Licensed tracks only (for example CC BY with the credit in the caption). Never Kluey's "In this town" track or audio ripped from a reference video.
- Meme sound effects go between lines, never over speech or a fact.
- Narration about -14 LUFS overall.

## Export and posting

- 1080×1920, 30 fps, H.264 MP4. Not HEVC, not .mov, not 24 fps: some phones and apps handle those badly.
- Watch it once on a phone with sound before posting.
- Upload the original file to each app. Never repost a TikTok download to Instagram; the watermark hurts reach.
- Pick a cover frame with a big face and clear text, not the first frame.
- Put a one-word question in the caption that people can answer in the comments, then reply to and pin a good answer.

## Pre-post checklist

- [ ] Character and title/rule object visible at 0 s
- [ ] Every line is a visible action; townsfolk react to the big moments
- [ ] A joke or turn about every 5 s, all the way through
- [ ] No reveal spoiled early
- [ ] Nothing overlaps a caption, counter or label; bottom 20% clear
- [ ] Close-ups only on punchlines and key moments
- [ ] Music bed under the whole video, dipping under the voice, licensed
- [ ] Watched once with sound on a phone
- [ ] 1080×1920, 30 fps, H.264 MP4
