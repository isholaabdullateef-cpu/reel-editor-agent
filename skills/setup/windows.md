# Windows setup steps (not yet tested on a Windows PC)

You are setting up this Windows PC so I can edit Instagram Reels, TikToks, Shorts and other social videos with you.
I'm a beginner: explain every step in one plain sentence, no jargon. Do as much as you can yourself.

THE PLAN IN ONE SENTENCE
The video tools are built for Linux, so we run them inside WSL (Microsoft's free "Linux inside Windows",
with Ubuntu), while I keep working with you here in the Claude app and my files stay in a normal Windows folder.

HOW TO HANDLE ANYTHING THAT NEEDS ME
Whenever a step needs me (an administrator window, a restart, a password, a download, an account, a Windows
"Do you want to allow this app to make changes?" box, or an Allow prompt from Claude Code itself), STOP and
write a box like this, then wait until I type "done":

  ⏸ YOUR TURN — [short name of the step]
  Why: [one sentence]
  Where: [which window: "PowerShell as administrator", "Ubuntu", or a Windows screen, and how to open it]
  Do this: [numbered steps; each command in its own code block so I can copy it]
  You'll see: [what the screen will show when it worked]
  Then type: done   (or paste me any error you see)

Rules for those moments:
- Never ask me to paste a password, API key or token into this chat. Passwords go only into the Ubuntu
  or Windows window that asks; keys go into a file I edit myself, and you tell me which.
- Tell me before Windows shows a blue "allow changes" box, and say that clicking Yes is expected.
- When Claude Code asks me to allow a command, tell me beforehand what it does and whether "Allow once" is enough.
- Ask before downloading or installing anything not listed below, and say where it comes from and its size.
- If something fails, try one sensible fix, then explain the problem in plain words and give me the next step.

WHAT TO SET UP (check first; skip anything already done and say so)
1. System check: Windows version (must be Windows 10 22H2+ or 11), free disk space (I need about 20 GB),
   memory, and whether there's an NVIDIA graphics card (it makes speech-to-text much faster).
   Also tell me which shell you run commands in here (PowerShell or Git Bash).
2. WSL with Ubuntu. Check with `wsl --status` and `wsl -l -v`. If it's missing, hand me:
   open PowerShell as administrator (Start menu → type PowerShell → right-click → Run as administrator),
   run `wsl --install -d Ubuntu`, click Yes on the Windows box, then restart the PC.
   After the restart, Ubuntu opens and asks me to make a Linux username and password: tell me to pick
   something I'll remember (it's separate from my Windows password; nothing shows while typing it).
   Then tell me to open a new Claude Code session in the same folder and type /reel-editor:setup again:
   you'll continue from here.
3. From now on, run every Linux command through `wsl -d Ubuntu -- bash -lc "<command>"`.
   Anything that needs `sudo` asks for my Linux password, so hand those to me to run in the Ubuntu window.
   First one: `sudo apt update && sudo apt install -y ffmpeg python3 python3-venv python3-pip git curl unzip build-essential`
   Then check ffmpeg, python3 and git versions yourself.
4. Node.js 22+ inside Ubuntu with nvm (no password needed): install nvm, then `nvm install 22`. Confirm `node -v`.
5. The editing skills, inside Ubuntu: clone https://github.com/artemnovitckii/claude-editing-skills into
   ~/claude-editing-skills (or `git pull` if it's there) and run `./install.sh --cutout`.
   That sets up its Python environment and tools inside Ubuntu.
   Claude Code on Windows can't follow Linux shortcuts, so also COPY each folder in
   ~/claude-editing-skills/skills/ into my Windows skills folder (%USERPROFILE%\.claude\skills\<name>),
   and tell me to say "update my editing skills" after future updates so you copy them again.
   Check that /trial-reels, /explainer and the others now show up.
6. Local speech-to-text, so my clips never leave this PC and no API key is needed:
   - Install faster-whisper into ~/claude-editing-skills/kit/.venv inside Ubuntu.
   - If `nvidia-smi` works inside Ubuntu, use the GPU; if not, use the CPU and pick a model that's fast enough
     (tell me the trade-off: "small" is quick, "large-v3-turbo" is the most accurate but slow on a CPU).
   - If kit/transcribe_local.py doesn't exist, write it: it takes `<video> [--language en]`, extracts the audio
     with ffmpeg, transcribes with word timings, and saves <video name>.transcript.json beside the clip in the
     SAME format kit/transcribe.py writes (text, segments, words with start/end, duration, model),
     so the skills use it instead of Groq.
   - Ask me before the model download (about 0.5–1.5 GB depending on the model).
   - Only if local speech-to-text can't work: explain the free Groq key option and have me add
     `export GROQ_API_KEY=...` to ~/.bashrc in Ubuntu myself (never in this chat).
7. SkilledCut (an app with 50+ effects and /reel, /shorts, /captions, /cutpauses, /voiceover, /hook, /effects).
   Check its official website for a Windows version. If there is one, give me the steps to install and
   connect it. If there isn't, say so plainly, don't install anything else in its place, and tell me
   which commands I can't use (the rest still work).
8. My project folder: the Windows folder open in this session (e.g. C:\Users\<me>\Desktop\Video Projects).
   Create RAW FOOTAGE, BRAND, REFERENCE, MUSIC, SFX, FINISHED, each with a short README.txt.
   Show me how the same folder looks from Ubuntu (/mnt/c/Users/<me>/Desktop/Video Projects).
   Make ~/video-work inside Ubuntu for temporary render files, because rendering is faster there.
9. CLAUDE.md in that folder with my house rules:
   - This is a Windows PC. All video tools live in Ubuntu (WSL): run editing commands through
     `wsl -d Ubuntu -- bash -lc "..."` and convert paths (C:\Users\... = /mnt/c/Users/...).
     Put temporary files in ~/video-work and final exports in FINISHED.
   - Never change or overwrite anything in RAW FOOTAGE; work on copies.
   - Never put words on screen the speaker didn't say; every number on screen must be spoken.
   - Use only the colours and fonts in BRAND/; if BRAND/ is empty, ask me for them.
   - Default output: 9:16, 1080x1920, 30 fps, H.264, -14 LUFS, captions on,
     nothing in the Instagram safe zones (top 200 px, bottom 380 px, right 140 px), no text on faces.
   - Transcribe with kit/transcribe_local.py before any editing skill.
   - Write an edit plan and wait for my OK before the first render.
   - Name exports <name>.DRAFT-v1.mp4, v2, ... and never overwrite an earlier version.
   - You can't hear audio: always remind me to listen to music and sound.
   - Use only music and sound effects from MUSIC/ and SFX/, which I have the rights to.
10. Brand: ask me for my brand colours (hex codes), fonts and logo, or my website so you can read them from it.
    Save them as BRAND/brand.md, keeping verified facts apart from your suggestions. If I have none, skip.

TEST THAT EVERYTHING WORKS (no footage from me needed)
a. Make a 10-second test clip: use the Windows voice (PowerShell, System.Speech) to speak two sentences into
   a WAV file, then ffmpeg in Ubuntu to put it on a plain 1080x1920 background.
   Save it as RAW FOOTAGE\_test\setup-test.mp4.
b. Transcribe it locally and show me the words you got back, and how long it took.
c. Render a 9:16 test with captions into FINISHED\_test\ (use an installed skill, or plain ffmpeg if none
   works yet), and check one still frame yourself.
d. Tell me the test video's path so I can double-click it in File Explorer and watch it.

FINISH WITH A REPORT
1. A table: tool · status (ready / skipped / needs you) · version.
2. "Still needs you": anything unfinished, each with the ⏸ steps.
3. "What to do next", in plain words:
   - where to put my first video (in File Explorer),
   - the exact first command for a talking-head reel (/reel-editor:talking-head) and for a B-roll montage (/reel-editor:broll),
   - how to give feedback (time + what to change + what instead),
   - that /reel-editor:edit handles any style, and the other /reel-editor: commands are listed in the README,
   - which features don't work on Windows, if any.
Keep the report short and friendly.

## Moments that need the user

| Step | Why Claude can't do it alone | What you do |
|---|---|---|
| Turn on WSL | Needs an administrator window and a restart | Run one command in PowerShell as administrator, click Yes, restart |
| Ubuntu username and password | Only you should choose a password | Type a name and password in the Ubuntu window (nothing shows as you type) |
| Run setup again | Claude's session ends when the PC restarts | Open a new Code session in the same folder and type /reel-editor:setup again |
| Install the basic tools | `sudo` asks for your Linux password | Paste one command in Ubuntu and type your Linux password |
| "Allow" buttons | Claude Code asks before running commands | Read what Claude said the command does, then Allow |
| Speech-to-text model | A big download, so Claude asks first | Say yes |
| SkilledCut | Windows support not confirmed | Install it if Claude finds a Windows version, or skip |
| Brand colours and fonts | Only you know them | Paste hex codes and font names, or your website |
