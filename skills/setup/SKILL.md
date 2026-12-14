---
name: setup
description: Install and set up everything needed to edit videos with Claude (ffmpeg, Node, Python, editing skills, local speech-to-text, project folders, CLAUDE.md, brand) on a Mac or Windows PC. Use when the user runs /reel-editor:setup or asks to set up video editing for the first time.
argument-hint: "[mac | windows] (optional: detected automatically)"
disable-model-invocation: true
---
Set up this computer for video editing, for a beginner.

1. Work out the operating system: use $ARGUMENTS if the user gave "mac" or "windows", otherwise check it yourself
   (on macOS `uname` says Darwin; on Windows the platform is win32 or the shell is PowerShell). Say which one you found.
2. Read the matching file in this skill's folder and follow it exactly, from its first line to the final report:
   - Mac: [mac.md](mac.md)
   - Windows: [windows.md](windows.md). Tell the user first, in one line, that the Windows steps haven't been tested on a PC yet.
3. Keep the "⏸ YOUR TURN" protocol from that file for every step that needs the user. Never ask for a password, code or key in the chat.
4. At the end, tell the user that to edit from their phone they can run /reel-editor:phone-setup next.
