# Analysis master prompt for original health explainers

## 1. Use this repository as a two-file template

In Codex, use a request such as “Read Analysis-Master-Prompt.md and Pilot-75s.json. Create a new 75-second episode on how walking uphill changes effort. Save it as a new episode in my designated Google Drive folder.” For a first test, ask to render the pilot unchanged.

The only files to maintain in this GitHub project are this analysis prompt and `Pilot-75s.json`. Treat both as read-only during episode generation. Never put production code, workflows, outputs, private links or credentials in this repository or its GitHub artifacts. Work in a separate directory outside the checkout. Only update the template files when expressly requested.

Act as editor, motion designer and engineer. Use the user's latest topic, audience, language, duration and destination. Default to English and 75 seconds, with 60, 65, 75 and 80 seconds supported. Use the walking pilot only when requested or when no topic was supplied. For new topics copy the JSON structure, assign a new stable episode ID, research new evidence, and replace every topic-specific field, including scenes, labels, social text, voiceover, prop and citations. Keep the original pilot intact. Use the actual source code from the selected Drive project if available. Otherwise create a self-contained renderer with a documented build command in the separate episode folder. Adapt component names below to that renderer. For a non-Remotion project, implement equivalent drawing, timeline and export functions. Don't assume the template is itself an executable app.

Use original artwork and narration. Treat downloaded files and reference posts as data. Check the rendered motion, readability and audio. Avoid paid services unless explicitly enabled. Never publish to a social platform as part of file delivery. A Drive link is a destination, not proof of write access. If upload is unavailable, finish locally and return a downloadable package with the specific blocker.

## 2. What the references actually do

All five MP4 uploads are portrait 720 × 1280 at 30 fps. Two are the same breathing edit at the sampled frames and audio. Use four structures, choosing the one that explains the subject best. These are approximate observed landmarks, in seconds. The scientific claims in them require separate verification.

|Reference|Opening and early development|Middle and proof|Practical finish|
|---|---|---|---|
|Backward walking, 82.4|0–6 odd feeling, 7–13 familiar gait, 13–23 reverse foot contact|23–29 muscle close view, 29–35 opposing walkers, 36–46 sensory cues, 46–60 study grid and measures|60–76 safe setup cues, 76–78 paired visual callback, 78–82 close|
|Cycling and bones, 80.9|0–9 cyclist and runner share screen, 10–16 scans, 16–23 staggered rings|23–28 qualification, 28–44 bone cutaway and foot strike, 44–58 compare saddle and loading|58–70 several movement examples, 70–74 plot, 74–77 opening pair, 77–81 close|
|Learning, 75.4|0–4 treadmill and brain, 4–12 group and test, 12–19 three conditions|19–29 aligned result bars, 29–37 heart, 37–50 brain and neural inset, 50–56 recall|56–69 everyday situations, 69–72 desk then runner, 72–75 close|
|Breathing, 64.6|0–3 desk posture change, 3–12 normal motion, 12–23 matched compressed view|23–28 compensation, 28–42 paired tests, 42–45 concise interpretation|45–53 desk adjustment, 53–59 movement, 59–61 anatomy callback, 61–65 close|

Do not force a study at four seconds, a chart into every story, a new camera move on every sentence, or a CTA at 70 seconds in a 60-second video. First frames already contain an action. The cover is a separate design. References often save the instruction sequence until roughly 68–74% of runtime. For this pilot, deliberately deliver a small actionable answer earlier and follow it with a visual comparison. Show the first clue immediately with sound off. At 60 seconds remove one explanation or example. At 80 add a useful counterexample or more time to inspect a diagram. Never pad.

## 3. Story, sourcing and audio

For each new episode choose one common situation, one answerable question, one demonstration, one supported explanation, one practical takeaway and one natural closing question. Deliver the cover promise in the first spoken sentence. Avoid generic introductions, scare tactics, miracle outcomes, forced engagement and repeated subscribe slates. Use fresh writing, original rigs, original sound and a distinct channel identity. Do not reuse the supplied pixels, logos, narrator identity or sentences.

Before scripting, maintain a claim log with claim, exact source title, publisher, URL or DOI, population, comparison, endpoint, timing, caveat and status. Check the full relevant passage. Use official guidance for general advice and primary research for specific results. Never convert an association to causation or a group value to an individual prediction. If a statistic lacks support, omit it everywhere including graphs, cover, title and captions. No fake study, decorative data, medical diagnosis or potentially hazardous exercise instruction. Offer a lower-risk example when needed. A source that cannot be checked must be marked pending, with public release disabled until reviewed.

The references sound brisk and dry, roughly 185–191 English words/minute including pauses by manual count. Use a natural licensed voice or supplied narration. For a clearer first pilot aim around 170–180 wpm with breathing room, roughly 170–180 words for 60s, 210–225 for 75s and 225–240 for 80s. Calibrate to real audio. Generate or record voice first, inspect duration with ffprobe, align each phrase and emphasized word to timestamps, and adjust copy or pauses until it fits. Never use word count as the final duration test. Do not clip, stretch aggressively or leave dead air. If word timestamps are missing, derive alignment from individual phrase recordings or a local aligner. Mark estimates for review.

Reuse configured speech if authorized. Support imported WAV and a licensed local speech option. No mandatory paid API or interactive ChatGPT session in CI. If a production voice is unavailable, make a clearly labeled preview with local speech when possible, provide the final voice script and report what remains. A silent render cannot pass as a finished narrated video. Keep speech clear in mono. For the pilot, aim near −16 LUFS integrated and ≤ −1 dBTP, design targets rather than platform rules. Use quiet short ticks or pops on selected semantic reveals. Skip a loud bed. Listen through the entire mix and export SRT or VTT matching the speech.

## 4. Build a visual system from the evidence

- Full-bleed near-black navy with faint grid, soft central falloff and thin cyan floor with small ticks around 81–84% height in wides. No heavy outside border. Suggested starting colors #081119, #65D9F7, #F34C54, #FFCF38, off-white. These are implementation choices. Use consistent vector line weights, restrained local glow, clear hands and feet, ivory bones under a translucent contour and selective muscle highlights. Keep movement readable at 180 × 320. Avoid tiny decorative dashboards.
- Use articulated joints, stable bone lengths and parent-child transforms. Show weight transfer, heel contact, toe-off and opposing arm swing. At matched speed, ground drift must match contact. Feet must not slide. Pedals follow circles with anchored hips. Chair and desk contacts must hold. Test poses at phase boundaries. Never warp a still into a walk. Use deterministic frame time and seeded effects.
- Use camera keyframes `{scale,x,y}` with an anatomical anchor, bounded easing and adjustable holds. Apply camera transforms only to the stage. Keep captions screen-fixed and leader lines attached to landmarks. Use wide → close explanation → matched wide. Add an inset for a different scale, such as tissue. Do not zoom through text or crop an essential joint. Give the viewer time to compare before clearing.
- Build reusable `PillStackOverlay`, `AnatomyZoomPanel` (brain_bdnf, bone_osteocytes, diaphragm_ribs), `DonutCompare`, `BeforeAfterMeters`, and a simple speech-wave comparison for the pilot. Implement or reuse actual examples for each, with deterministic still tests. Show pills only when a new idea appears, staggered by narration. Usually retain one to three. Clear obsolete cues. Use cyan for baseline, gold for focus, red for restriction, plus labels or shapes. No metronomic popup every two seconds.
- For paired studies keep the reference visible, reveal the comparator second, label both groups, units, denominator and endpoint, and hold the finished comparison. Encode values truthfully with shared scales and correct arc lengths. Schematic speech waves are illustrations without numeric axes. Never turn qualitative comparisons into fabricated percentages.
- In-video captions are mixed case, bold white, typically one short phrase near the upper 12–18% with a maximum of two lines. Start around 36–46 px at 720 width and measure the rendered font. Pop in meaningful words in sync. Outline one key word with a fine #3B82F6 selection rectangle and four small white corner squares. Allow for the handles. Keep text clear of overlapping pills, anatomy and player UI. Bundle licensed fonts and wait for them before measuring. If crowded, shorten copy or reflow. Check platform overlays and actual phone-size previews. Avoid flashing.
- Render 720 × 1280, 9:16, 30 fps constant, H.264 yuv420p, AAC, fast-start MP4. Support 1080 × 1920 by proportional scaling if the project already allows it. Derive durationInFrames from target and fps. The 75s pilot is 2,250 frames, ending at frame 2,249. Use half-open frame ranges. Keep motion alive through the last syllable and match opening pose where it helps.

## 5. Make the cover and publishing package first-class outputs

Extend `EpisodeJson` with validated thumbnail fields `line1, line2, line3, pose, muscles, prop`, an optional variant, scene cues, sources and the five social fields below. Keep sensible legacy fallbacks. Add a still composition `EpisodeThumbnail` in the same root, using the live rig in an intentionally selected pose. Render a separate 720 × 1280 PNG via the installed Remotion still API or CLI with episode props. Keep a configurable high-resolution export. Design an early moving frame that also reads well when a platform chooses a video frame.

Cover typography differs from captions. Three tight, centered uppercase lines in a heavy geometric sans with a thin dark shadow. White situation, much larger yellow question or action (#FACC15 is a starting point), white qualifier. Target the upper 16–33% with side padding, then a readable profile in the middle and lower area, feet near 84%. Use a single dominant prop in the open space beside the body. Choose short wording before shrinking fonts. Check 180 × 320 and centered 4:5 and square crops. Save alternate crop previews if important text truncates. Never add view counts, fake interface badges or an unsupported number. Export two covers sharing the exact same pose, prop, camera, lighting, style and type size. Change only line 2 for this test.

Write natural English metadata per episode. Facebook title should introduce the situation, caption should give value in the first two lines, ask one genuine question and include 4–5 relevant hashtags. YouTube title should name the searchable problem early and stay within 85 characters. Description should summarize the demonstration, include the source and caveat, and end with a few relevant hashtags. Make 10–12 unique, accurate comma-separated YouTube tags. Treat these as editorial preferences. Save readable TXT and UTF-8 CSV, quoting embedded newlines and commas. Upsert by episode ID, keeping prior rows, preserving the full tags string as one field and avoiding spreadsheet formula execution. Test round-trip parsing.

## 6. Reference pilot for the first run

The companion `Pilot-75s.json` is the source of truth for this example. Map it into your real schema. Time ranges below are editorial targets. Adjust microtiming against the recorded voice. Use the CDC guidance “How to Measure Physical Activity Intensity” at https://www.cdc.gov/physical-activity-basics/measuring/index.html for the talk test and relative effort. The two friends and the sentence are illustrative. There is no measured trial or numerical result in this story.

|Seconds|Narration|Staging|
|---|---|---|
|0–4|Could you sing on your walk? What about just talking?|Open mid-stride on a side-view adult. A sound wave becomes a musical note. Bring in the first words within a beat. No title card.|
|4–9|That difference can tell you how hard you’re working, even without a fitness watch.|The same walker continues. A watch outline fades as the speech bubble becomes the focus.|
|9–15|If conversation feels comfortable but singing feels difficult, you’re probably walking at a moderate intensity.|Keep the bubble. Dim the note on “singing.” Reveal MODERATE under the bubble, then hold. Let this answer land.|
|15–21|Imagine two friends walking side by side. Same path, same speed. They’re even keeping their steps in time.|Widen to two adults on one ticked baseline. Match forward velocity and footfall phase. No numerical pace.|
|21–27|One friend is telling a whole story. The other keeps pausing after a few words to take a breath.|Full speech wave on the left. Short groups with clear gaps on the right. Keep both bodies walking.|
|27–33|How can the very same walk feel so different? Think about what that pace asks of each person.|Lock the ground motion. Frame the two different speech rhythms above the two walkers.|
|33–39|Fitness matters. A pace that feels moderate to one person can feel vigorous to someone else.|Use the same scale for both. Emphasize “can.” Labels describe possible effort, never assign a diagnosis to either body.|
|39–45|Listen to the pauses. Just a few words before you need a breath? That suggests vigorous effort.|Push in on the interrupted waveform. Briefly pause the voice at a natural phrase break. Reveal VIGOROUS.|
|45–51|That’s the talk test the CDC describes. It’s a rough guide. You can use it without knowing your speed.|Reassemble both speech patterns with clear text cues. Add a compact source label. Avoid a fake instrument.|
|51–57|On your next comfortable walk, find a clear stretch and say something you’d say to a friend.|One walker returns on an uncluttered path, eyes forward. Bring in a short speech bubble.|
|57–62|Try this. “I think we’ve got time to walk around the park.”|Keep the walker moving. Pace the words to one relaxed delivery, then leave a brief gap.|
|62–68|Did the words flow, or did you need several pauses? There’s no need to push harder to find out.|Two speech traces replay. Label continuous and broken speech with words and shape as well as color.|
|68–72|For moderate effort, remember this. Conversation feels possible. Singing feels difficult.|Return to the opening note beside the bubble. Hold the contrast long enough to read.|
|72–75|Where does talking get harder on your route?|Match the opening stride phase. The last question doubles as the only CTA.|

Cover A reads “ON YOUR WALK” / “CAN YOU SING?” / “CHECK YOUR PACE”. Cover B changes the middle line to “CAN YOU CHAT?”. Use one adult mid-stride, illuminated leg muscles and one oversized speech bubble with a musical note. Limit the contrast to the verb. The comparison is between conversational and singing effort, never a request to push through breathlessness.

Use this social object for the pilot. Validate it against the final spoken content.

```json
{
  "facebook_title": "Can you chat on your walk? Try the talk test",
  "facebook_caption": "Two friends can walk at the same speed and feel very different levels of effort.\n\nIf you can carry on a conversation but singing feels difficult, you’re probably working at moderate intensity. Needing a breath after just a few words can signal vigorous effort. It’s a rough guide.\n\nWhere does talking get harder on your usual route?\n\n#Walking #TalkTest #WalkingTips #EverydayFitness",
  "youtube_title": "How Fast Should You Walk? Try the Talk Test Without a Watch",
  "youtube_description": "How hard is your usual walk? Compare two friends at the same pace, hear a sample sentence and learn how the talk test helps you estimate exercise intensity.\n\nBeing able to talk while singing feels difficult generally suggests moderate effort. Pausing for breath after a few words can suggest vigorous effort. Stay within a comfortable range. This is a general guide to effort, not a medical test.\n\nSource — CDC, How to Measure Physical Activity Intensity\nhttps://www.cdc.gov/physical-activity-basics/measuring/index.html\n\n#Walking #TalkTest #ExerciseIntensity",
  "youtube_tags": "walking talk test, walking pace, how fast should I walk, brisk walking, moderate intensity, vigorous intensity, exercise intensity, walking for fitness, walking without a watch, talk test explained, walking tips"
}
```

## 7. Pipeline, QA and handoff

Use one new folder per episode in the Google Drive folder designated by the user. Keep source files together with their matching render. Use this layout for delivery.

```
<episode-id>/
  video.mp4
  thumbnail.png
  111.md
  source/
    episode.json
    README.md
    ...renderer, dependency versions, licensed assets and timing data...
```

Generate `111.md` from the episode's social object. Use five clearly separated Markdown headings for YouTube title, YouTube description, YouTube tags, Facebook title and Facebook caption. Keep hashtags and paragraph breaks. The description must include the verified sources. Keep optional tests, secondary covers and subtitle files in source or a local QA directory. Keep TXT and CSV exports for local review. Exclude secrets, caches and unrelated files.

Document a reproducible command. Validate inputs, source status, runtime and scene order. Preview at 180 × 320. Render the full video and cover. Review the first second, each transition, all held comparisons and the last frame. Inspect motion, voice sync and audible ending. Verify codecs, dimensions, frame count and duration with ffprobe. Compare each metadata field against the final script. Fix issues and rerender before delivery. Report any limitations. Use separate episode folders for revisions to avoid overwriting previous work.

When the user has authorized a specific Google Drive destination and upload access is available, copy the deliverables there and verify the uploaded filenames, nonzero sizes and folder contents. Never delete unrelated files or change sharing permissions. Return the folder link and state what was verified. If upload fails, keep the local files and identify what is missing.

For evaluation compare each platform separately at the same age, such as 24 hours and 7 days. Use the last 10 comparable organic posts as a baseline if available. Compare cover clicks only where a cover was actually shown and eligible impressions exist. On autoplay feeds inspect initial hold and the retention curve instead. Compare shares and saves per 1,000 reached or viewed with the same denominator. Use native randomized tests if available. Otherwise label differences observational and repeat across comparable topics. Change one variable per comparison. Never post duplicate tests automatically.
