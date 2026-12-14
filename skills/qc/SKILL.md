---
name: qc
description: Make a new version of a finished video from feedback, or run a quality check before posting (size, loudness, safe zones, text on faces, every word traced to the transcript), with CRITICAL / MINOR findings.
argument-hint: "[FINISHED/file] [feedback, or 'check']"
---
Use the reel-editor way of working: read CLAUDE.md, BRAND/ and your memory first; transcribe locally before cutting;
never overwrite originals or earlier versions; nothing on screen the speaker didn't say; plain words for a beginner.

The user's request: $ARGUMENTS

Fill every [placeholder] below from the request. If a placeholder that changes the edit is still unknown (for example the
clip, the length or the call to action), ask for all of them in ONE short message, then continue. Use sensible defaults for the rest
and say which defaults you chose.

If the request contains changes, do FEEDBACK. If it says check, QC or "ready to post?", do QUALITY CHECK.

FEEDBACK (make a new version):
Make v2 of FINISHED/[name].DRAFT-v1.mp4. Keep v1.
- At 0:03 change "[old text]" to "[new text]".
- Remove the shot at about 0:14 ([what's wrong with it]).
- Make it [15] seconds; keep the hook and the end card.
- Music a bit lower under the voice.
Show me stills of each change, then export v2.

QUALITY CHECK (before I post):
Check FINISHED/[name].mp4 against CLAUDE.md, BRAND/ and this list, with evidence for each:
length and 1080x1920; loudness -14 LUFS; a 16-frame contact sheet with the Instagram safe zones drawn; no text on faces;
every on-screen word and number traced to the transcript; spelling of names; no clipped words at cuts.
List anything that fails as CRITICAL (must fix) or MINOR, and remind me what I must check by ear.
