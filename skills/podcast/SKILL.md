---
name: podcast
description: Turn a long podcast or webinar into several 30–60 s vertical clips: finds the strongest moments, reframes to 9:16, follows the speaker, adds hook titles and captions. Use when the user runs /reel-editor:podcast or asks for this style of edit.
argument-hint: "[episode file in RAW FOOTAGE]"
---
Use the reel-editor way of working: read CLAUDE.md, BRAND/ and your memory first; transcribe locally before cutting;
never overwrite originals or earlier versions; nothing on screen the speaker didn't say; plain words for a beginner.

The user's request: $ARGUMENTS

Fill every [placeholder] below from the request. If a placeholder that changes the edit is still unknown (for example the
clip, the length or the call to action), ask for all of them in ONE short message, then continue. Use sensible defaults for the rest
and say which defaults you chose.

## Podcast to shorts

Turn RAW FOOTAGE/[episode file] into short vertical clips for Reels, TikTok and Shorts.

1. Transcribe the whole episode locally.
2. List the 6 strongest moments as a table: start–end timecode, length (30–60 s), the opening line, why it works on its own, and a hook title. Don't render yet; wait for me to pick.
3. For each clip I pick:
   - Start on the most interesting sentence, not on filler; end on a complete thought.
   - Reframe to 9:16 and follow whoever is speaking (or stack both speakers top and bottom if they talk over each other).
   - Hook title in the first 3 s (their words), word-by-word captions, speaker names as small labels the first time each speaks.
   - Cut long pauses and "um"s, but keep the conversation feeling natural.
   - Light music bed only if it doesn't fight the voices; -14 LUFS.
4. Check each clip makes sense to someone who never heard the episode.
Export FINISHED/[show]-clip-01.DRAFT-v1.mp4, -02, ... (use /shorts if it fits).
