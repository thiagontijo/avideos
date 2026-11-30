# AVideos

An agent skill that edits your trip photos and videos into a vertical reel the way a human editor would: it watches every clip, scores the quality of each moment, keeps only the strong ones, shows you a storyboard, and renders only after you approve.

## Why

Most auto-editors grab random seconds and fill time. AVideos does the opposite:

- **Watches everything.** Contact sheets every 0.5 s, plus sharpness, motion and exposure measured for every second.
- **Quality first.** Each moment gets a 1–5 score for subject visibility, light, sharpness, action and camera. Only strong moments go in. If there aren't enough, the reel gets shorter instead of weaker.
- **No look-alikes.** Repeated files are caught by comparing frames, not names. Cuts from the same moment are removed, and every pair of cuts is measured for similarity.
- **Learns your taste.** It keeps a list of what you liked and what you rejected, and never offers a rejected moment again.
- **You approve first.** A storyboard page shows every slot (looping preview, start, peak and end stills, timecodes, a backup option), plus a repetition check and a list of what was thrown out and why.
- **Clean output.** No captions or text unless you ask, no music unless you ask (add a trending song in the app), camera watermarks cropped out, 1080x1920 at 30 fps.

## Use

Say **"AVideos"** and send your photos and videos. Then:

1. Pick version A (short, 15–20 s) or B (full, 25–35 s) on the storyboard.
2. Ask for swaps by slot number ("change 7", "make 8 longer", "remove 12").
3. Say "render" when it's right.

## Install

Copy this folder into your skills folder, for example `~/.claude/skills/avideos/`, or upload it as a skill in Claude.

The machine that runs it needs `ffmpeg`, Python 3, `opencv-python`, `numpy` and `pillow`.

## License

MIT. See [LICENSE](LICENSE).
