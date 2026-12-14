# reel-editor-agent

A **Claude Code plugin** that turns Claude into your short-form video editor. Built for beginners: one command sets
everything up, and one command per style edits your clip into an Instagram Reel, TikTok or YouTube Short.

- **Setup in one command** on a Mac or Windows PC, plus an optional phone setup so you can edit from your iPhone or Android.
- **A `reel-editor` agent** that plans first, edits, checks its own work and exports drafts, never touching your originals.
- **Ready-made styles**: talking head, podcast clips, interview/testimonial, B-roll montage, trial reels, and a QC check.

## 1. Install

You need the Claude desktop app (or Claude Code in a terminal) and a paid Claude plan.

In Claude Code, type these two lines (one at a time):

```text
/plugin marketplace add isholaabdullateef-cpu/reel-editor-agent
/plugin install reel-editor@reel-editor-agent
```

Or from a terminal:

```bash
claude plugin marketplace add isholaabdullateef-cpu/reel-editor-agent
```

```bash
claude plugin install reel-editor@reel-editor-agent
```

## 2. Set up (once)

1. Make an empty folder on your Desktop called `Video Projects`.
2. Open the Claude desktop app, click **Code**, and choose that folder.
3. Type `/reel-editor:setup` and press Enter.

Claude installs the tools itself (ffmpeg, Node, Python, the editing skills, speech-to-text that runs on your computer),
makes your project folders and asks for your brand. When a step needs you (a password, a click, a restart, a big
download), it stops and shows a **⏸ YOUR TURN** box that says exactly what to do. Do it, then type `done`.
Never paste a password or key into the chat.

- **Mac:** Apple Silicon recommended.
- **Windows:** uses WSL (Microsoft's free "Linux inside Windows"). Needs Windows 10 22H2+ or Windows 11. *Not yet tested on a PC:*
  if you hit an error, paste it to Claude and please open an issue.
- **Phone:** after the computer setup, run `/reel-editor:phone-setup`. Your phone becomes a remote control for the computer
  (Claude's Remote Control): send clips from the Claude app and get finished reels back through a shared cloud folder.
  The computer must stay on with the Claude app open. *Not yet tested end to end.*

## 3. Edit

Put your clip in `Video Projects/RAW FOOTAGE/`, then type one of these:

| Command | What you get |
|---|---|
| `/reel-editor:edit` | Not sure? Give a short brief; Claude suggests a style, plans, edits and checks |
| `/reel-editor:talking-head my-clip.mp4 30s` | A captioned 30–60 s Reel with hook, name card, cards and music |
| `/reel-editor:podcast episode.mp4` | The 6 best moments as vertical clips (you pick which to render) |
| `/reel-editor:interview interview.mp4` | A 60–90 s testimonial story without the interviewer's questions |
| `/reel-editor:broll my-clips-folder 30s` | A beat-matched montage with hook → problem → solution → CTA text |
| `/reel-editor:trial-reels my-clip.mp4` | 3 versions to A/B test as Instagram trial reels |
| `/reel-editor:qc FINISHED/my-reel.mp4 check` | A pre-post check, or a new version from your feedback |

Or just ask: *"Use the reel-editor agent to turn RAW FOOTAGE/intro.mp4 into a 30 second reel."*

Claude always shows you a plan before it renders, exports to `FINISHED/` as `DRAFT-v1`, `v2`, …, and tells you what to
check by ear.

## Skills it uses

The setup installs or connects these. You never have to run the tools yourself.

### The basics (start here)

| Skill | What it does | Use it for |
|---|---|---|
| `ffmpeg` | The video engine underneath everything: cuts, joins, resizes, grades and exports video. Claude installs it; you never touch it. | Not a slash command |
| `transcribe_local.py (Whisper)` | Turns speech into text with the exact time of every word, on your own computer. Every edit starts here. | Claude runs it for you |
| `CLAUDE.md + memory` | Your house rules and Claude's notes from past edits (your brand, your speaker, mistakes to avoid), read at the start of every session. | A file in your folder |
### SkilledCut skills (one-command edits)

| Skill | What it does | Use it for |
|---|---|---|
| `/reel` | Makes a finished Reel from a raw clip: cuts pauses, adds captions and visuals behind the speaker. The fastest way to a full edit. | Talking head |
| `/shorts` | Turns a long video or podcast into several vertical clips: finds the best moments, follows the face, adds captions and a hook. | Podcasts, webinars |
| `/captions` | Adds animated word-by-word captions and an optional hook title. Nothing else changes. | Quick posts |
| `/cutpauses` | Removes pauses and dead air only. Can also give you a Premiere Pro or DaVinci Resolve timeline. | Long recordings |
| `/effects` | Adds one of 50+ studio effects (spotlight, comment box, orbit, glass widgets…) at a moment you choose, or lists them. | Adding flair |
| `/hook` | Makes a 2–3 second reaction clip (shocked, laughing, confused…) with a native-looking caption, to post on its own or open a video. | Hooks |
| `/voiceover` | Adds an English AI voice-over from 25+ voices; your original audio is lowered or replaced. | B-roll, explainers |
| `SkilledCut templates` | Ready-made looks applied to your clip: amber (gold serif key words), wine, plum, cobalt, big-word, layers, glass, notebook, throwback, studio and crayon (illustrated scenes), vox, explainer, bold, float-ad, and lookbook (photos). Ask Claude for preview stills to compare. SkilledCut is a Mac app; Windows support isn't confirmed. | Whole look in one go |
### Editing-skills kit (styled talking-head reels)

| Skill | What it does | Use it for |
|---|---|---|
| `/trial-reels` | The same clip as 3 different-looking reels (yellow title, post-card header, framed stat) to A/B test as Instagram trial reels. | Testing |
| `/explainer` | You at the bottom in a rounded panel; the top explains your point with a before/after or a list. | Tips, how-tos |
| `/split-screen` | Visuals in the top half, you in the bottom half, bold captions on the line between. | Step-by-step series |
| `/behind-the-person` | Cuts you out and puts a panel behind you (your post grid, a bar chart, a screenshot); big words land on your chest. | Results, growth |
| `/ranking-list` | A tier list (S to F) on your chest; each item pops up when named and drops into its tier. | Opinions |
| `/storytelling` | Three image cards across the top with a bold title, over one continuous take, with simple captions. | Stories |
| `/scene-switch` | Photo backgrounds change behind you while you stay in frame. | Travel, before/after |
| `/picture-stack` | A few photos float above you, then one takes focus. | Showing examples |
| `/visual-notes` | An image above you zooms from the full view to one important detail. | Pointing something out |
| `/shape-shift` | Round photo subjects match-cut into each other above you. | Visual transitions |
| `/orbit-reel` | Image cards orbit around you in 3D, passing behind your head. | Eye-catching intros |
### Brand templates (your house style)

| Skill | What it does | Use it for |
|---|---|---|
| `Build your own` | Ask: "Make a brand reel skill from BRAND/ and my best video in FINISHED/." Claude writes a template you can reuse with one command. | Any brand |
### Helpers for the creative side

| Skill | What it does | Use it for |
|---|---|---|
| `ad-creative` | Writes and judges hooks, headlines and angles for paid ads, and suggests what to test. | Hooks and ad copy |
| `marketing-psychology` | Explains why a hook or message works (curiosity, contrast, social proof) so you can choose better. | Picking hooks |
| `copywriting` | Writes the post caption, on-screen lines and calls to action in a clear voice. | Captions |
| `short-video-distribution` | Prepares the post: caption, title, hashtags and where to publish. Publishes nothing without your yes. | Posting |
| `media-use` | Finds or makes media for a video: music, sound effects, icons, images, voice-over, cut-outs, colour looks. | Missing assets |
| `hyperframes` | Builds motion graphics from HTML and renders them to video: title cards, animated charts, captions and overlays. | Custom graphics |
| `reverse-any-video` | Rebuilds a video you like as an editable project, checked frame by frame, so you can learn or adapt its style. | Learning a style |
| `style-sampling` | Makes a new episode in a proven explainer style (collage, finance, science, 3D) on your topic. | Explainer series |
| `video` | Helps you choose the right way to make a video: screen recording, AI avatar, generated, or templated. | Planning |

## What's inside

```text
.claude-plugin/plugin.json       the plugin
.claude-plugin/marketplace.json  lets people install it from this repo
agents/reel-editor.md            the editor agent
skills/setup/                    /reel-editor:setup (Mac and Windows steps)
skills/phone-setup/              /reel-editor:phone-setup
skills/edit, talking-head, podcast, interview, broll, trial-reels, qc
```

## Third-party tools

This repo contains only instructions. The setup downloads other people's tools from their official sources, under their
own licences: [ffmpeg](https://ffmpeg.org), [claude-editing-skills](https://github.com/artemnovitckii/claude-editing-skills),
Whisper speech-to-text models, and optionally the SkilledCut app. Check music and fonts are licensed for your use.

## License

MIT
