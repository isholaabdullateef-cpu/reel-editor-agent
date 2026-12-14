# Phone setup steps (run on the computer)

Set up this computer so I can edit videos with you from my phone. I already ran the computer setup prompt in this folder.
I'm a beginner: explain every step in one plain sentence, no jargon. Do as much as you can yourself.

HOW IT WORKS (explain this to me first in 2 lines)
My phone can't run the video tools. You keep working on this computer, and the Claude app on my phone is a remote control
for this session (Claude calls it Remote Control). Clips I attach on the phone are downloaded to this computer.

HOW TO HANDLE ANYTHING THAT NEEDS ME
Same as the setup prompt: whenever a step needs me (my phone, an account, a setting, an Allow prompt), STOP and write a box
titled "⏸ YOUR TURN: <what>", with Why (one sentence), Do this (numbered steps that say whether they're on the PHONE
or the COMPUTER), You'll see, and "Then type: done". Then wait. Never ask me to paste a password, code or key into the chat.

STEPS (say "Step X of 7" as you go)
1. Check the setup is done: ffmpeg, the editing skills, speech-to-text and the folders (RAW FOOTAGE, FINISHED and so on).
   If anything is missing, tell me to run the computer setup prompt first, and stop.
2. Check Remote Control can work here: this Claude Code version supports /remote-control, and I'm signed in with a
   claude.ai account, not an API key. Remote Control needs a Pro, Max, Team or Enterprise plan; on Team or Enterprise
   an admin has to switch it on. If something is missing, explain it in one line and what to do.
3. Make a folder "FROM PHONE" in this project. Add to CLAUDE.md a "Working from my phone" section that says:
   - files I attach from the phone land on this computer (photos also in ~/.claude/uploads); copy each new clip into
     RAW FOOTAGE/ with a clear name and tell me its name and length before editing;
   - if an attachment "did not arrive", tell me and suggest the shared folder from step 4 instead;
   - when a video is finished, also copy it to the shared folder from step 4 and tell me where to find it on my phone;
   - keep replies short: I'm reading on a small screen.
4. Shared folder, so finished reels reach my phone (and big clips reach you). Ask me which cloud app I use on my phone:
   iCloud Drive, Google Drive, OneDrive or Dropbox. Find that app's folder on this computer (if it isn't installed,
   give me a ⏸ YOUR TURN box to install it from the official site and sign in). Make "Video Projects Phone" in it, with
   "TO EDIT" and "READY TO POST" folders inside, and write both paths into CLAUDE.md.
5. Keep the computer awake while I'm away: explain how (Mac: System Settings › Battery or Energy, keep the Mac from
   sleeping when the display is off while plugged in; Windows: Settings › System › Power, Sleep = Never when plugged in).
   Show it as a ⏸ YOUR TURN box. Remind me the Claude app has to stay open.
6. Connect my phone, as one ⏸ YOUR TURN box:
   PHONE: install the Claude app (App Store or Google Play) and sign in with the same account as this computer.
   COMPUTER: type /remote-control in this session (or tell me how to start a new session in this folder and run it there).
   PHONE: open the Code tab in the Claude app (or claude.ai/code in the browser) and open this session.
   Ask me to send "hello from my phone" from the phone, and confirm you got it.
7. Test it end to end: ask me to attach a short clip (5–15 s) from the phone. Copy it into RAW FOOTAGE/, make a quick
   9:16 test with captions, save it to FINISHED/ and to READY TO POST, then tell me how to open it on the phone and
   save it to my camera roll (Files app on iPhone, or the Drive/OneDrive/Dropbox app on Android).

FINISH WITH THIS REPORT
- What works now, in plain words.
- "Every day from your phone": the 4 steps (computer on with Claude open → open the session in the Claude app →
  attach a clip and run a /reel-editor: command (or type a request) → open READY TO POST, save it and post).
- Anything that didn't work, and what I should do about it.

## Moments that need the user

| Step | Why Claude can't do it alone | What you do |
|---|---|---|
| Claude app on the phone | Only you can install apps on your phone | Install it from the App Store or Google Play and sign in |
| Cloud folder app | It needs your account | Install iCloud Drive, Google Drive, OneDrive or Dropbox on the computer if it's missing, and sign in |
| Keep the computer awake | It's a system setting | Change the sleep setting as Claude shows |
| Turn on Remote Control | You start it from the computer | Type `/remote-control` in the session |
| Open the session on the phone | It's on your phone | Code tab in the Claude app, then pick the session |
| Test clip | It's on your phone | Attach a short clip, then save the result to your camera roll |
