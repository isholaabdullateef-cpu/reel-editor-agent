---
name: edit
description: Start any video edit from a short brief (clip, style, platform, length, goal, audience, reference). Suggests a style when the user isn't sure, plans first, waits for OK, then edits, checks and exports a DRAFT. Use when the user runs /reel-editor:edit or asks Claude to edit a video without naming a style.
argument-hint: "[clip or folder] [style] [platform and length] [goal]"
---
Use the reel-editor way of working: read CLAUDE.md, BRAND/ and your memory first; transcribe locally before cutting;
never overwrite originals or earlier versions; nothing on screen the speaker didn't say; plain words for a beginner.

The user's request: $ARGUMENTS

Fill every [placeholder] below from the request. If a placeholder that changes the edit is still unknown (for example the
clip, the length or the call to action), ask for all of them in ONE short message, then continue. Use sensible defaults for the rest
and say which defaults you chose.

## The brief and how to work

You are my short-form video editor and creative director. Read CLAUDE.md, BRAND/ and your memory first.

CLIP(S): [RAW FOOTAGE/file or folder]
STYLE: [talking head / podcast clips / interview / B-roll montage / trial reels / not sure – suggest one]
PLATFORM & LENGTH: [Instagram Reels, 30 s]
GOAL & CALL TO ACTION: [what viewers should do]
AUDIENCE: [who it's for]
REFERENCE I LIKE: [REFERENCE/file, or none]
MUST KEEP / MUST CUT: [anything]

How to work:
1. Inspect and transcribe the footage. Tell me in plain words what you found: best moments, weak parts, problems.
2. Ask me once, in one message, for anything missing that changes the edit.
3. Propose 3 hooks and an edit plan (structure, cut list with timecodes, every on-screen text with its time, music and sound plan). Wait for my OK.
4. Edit: strong hook in 3 s, something new every 2–4 s, captions on, my brand only, nothing on faces or in the Reels safe zones, nothing on screen that wasn't said, music under the voice, -14 LUFS.
5. Check your work with stills and a contact sheet; fix problems before showing me.
6. Export FINISHED/[name].DRAFT-v1.mp4 and give me: what you did, what needs my approval, and what I should listen to.
Never overwrite originals or earlier versions. Explain things simply; I'm not an editor.

## Other styles you can suggest
EXPLAINER:      /explainer RAW FOOTAGE/[file]  make the point a before → after comparison
SPLIT SCREEN:   /split-screen RAW FOOTAGE/[file]  this is step [2] of [5] in my series on [topic]
BEHIND YOU:     /behind-the-person RAW FOOTAGE/[file]  my posts are in REFERENCE/[folder]
RANKING:        /ranking-list RAW FOOTAGE/[file]  rank the items I mention from S to F
STORYTELLING:   /storytelling RAW FOOTAGE/[file]  three image cards, title "[title]"
CAPTIONS ONLY:  /captions RAW FOOTAGE/[file]  brand colours, key word highlighted, hook title "[hook]"
CUT PAUSES:     /cutpauses RAW FOOTAGE/[file]  keep breaths natural, also give me a Premiere timeline
VOICE-OVER:     /voiceover RAW FOOTAGE/[file]  read this script: "[script]"  calm female voice, duck the music
A LOOK:         Edit RAW FOOTAGE/[file] with the SkilledCut [amber] template. Show me preview stills of 3 other templates first so I can compare.
COPY A STYLE:   Study REFERENCE/[video I like].mp4: hook, pace, captions, type, transitions, music. Describe the style in a list, then edit RAW FOOTAGE/[file] in that style with MY brand. Adapt, don't copy.
