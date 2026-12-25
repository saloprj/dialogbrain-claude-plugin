---
name: make-video
description: Make a short video and hand it over as an MP4 — an explainer, a promo, a reel, an animated intro, text and pictures that move — rendered on this machine with HyperFrames (an HTML page to video, no charge per video). Use when someone asks to make, create, generate or render a video, a clip, a reel, an animation or a motion graphic.
---

# Make a video

A video here is a web page with a timeline: HTML, CSS and GSAP animation that
the `hyperframes` command line plays in a headless browser and encodes with
ffmpeg. No paid model is called and nothing is charged per video.

It suits motion graphics: titles, text, shapes, charts, screenshots, logos and
pictures that move, with music or a voice track if the person gives one. It
does not film people or places. Filmed-looking footage is another tool,
`videos.generate` (a paid cloud model the workspace's owner switches on): offer
it only when the person asks for exactly that.

## 1. Can this machine render

```bash
command -v ffmpeg node; node -v; echo "${HYPERFRAMES_BROWSER_PATH:-no shared browser}"
```

- Needed: ffmpeg and Node 22.19 or newer. If `node -v` is older and the machine
  has a newer one beside it (look in /opt/node-v22*/bin), put that folder first
  in PATH for the commands below.
- On a DialogBrain session server the browser is shared and its path is in
  HYPERFRAMES_BROWSER_PATH. If that is empty or ffmpeg is missing there, say that
  video rendering is not set up on this server yet and stop. Do not install
  system packages and do not download a browser: on a shared server neither
  works.
- On a person's own computer HyperFrames downloads its browser at the first
  render.

## 2. Agree on the film in one message

Ask only for what is missing, all at once; with a clear request ask nothing,
say what you chose and make it.

- What it says: the text on screen, in the person's language.
- Where it is shown: landscape 1920x1080, vertical 1080x1920 (reels, stories,
  shorts), square 1080x1080.
- How long: 10 to 20 seconds unless they say otherwise.
- Their colours, logo, pictures, music (files they send; never invent a logo).

## 3. Write it

```bash
mkdir -p ~/workspace/videos && cd ~/workspace/videos
npx -y hyperframes@0.10.72 init NAME --skip-skills
cd NAME
```

Use that exact version in every command below: a newer one is not checked on
these servers. The new folder holds the composition (`index.html`) and the project's own
instructions for agents (`CLAUDE.md` and `AGENTS.md`, the same text): read
them before writing. The reference is offline:

```bash
npx -y hyperframes@0.10.72 docs data-attributes   # also: gsap, compositions, rendering, examples, troubleshooting
```

What breaks a render when it is missed:

- The root element carries data-composition-id, data-start="0", data-duration
  (seconds), data-width and data-height. Every timed element has data-start,
  data-duration and class="clip".
- One paused GSAP timeline per composition, registered under the composition's
  id, then seeked to 0. Timelines added to it are not paused.

```html
<script>
  window.__timelines = window.__timelines || {};
  const tl = gsap.timeline({ paused: true });
  tl.fromTo("#title", { opacity: 0, y: 40 }, { opacity: 1, y: 0, duration: 0.6 }, 0.2);
  window.__timelines["main"] = tl;
  tl.seek(0);
</script>
```

- Only what repeats exactly: no clock, no random numbers, no data fetched while
  it plays. Put the person's files in the project folder (assets) and name them
  by relative path.
- A font the server may not have is loaded in the page (a web font link);
  otherwise the text falls back to a plain sans serif.

## 4. Check, look, render

```bash
npx -y hyperframes@0.10.72 check
npx -y hyperframes@0.10.72 snapshot --at 1,5,9
```

Fix every error of the check. Then open the snapshot pictures it names and
look at them: a passing check does not show how it looks. Only then:

```bash
npx -y hyperframes@0.10.72 render --output renders/NAME.mp4
```

A render takes about as long as the film for plain motion and up to ten times
longer with heavy effects; run a long one in the background of your shell and
wait for it. On a shared server the render shares the session's memory and one
processor core:

- Up to 30 seconds at 1920x1080 and 30 frames a second is safe. For a longer
  film, or one with video footage in it, first render ten seconds of it with
  `--start 0 --end 10 --quality draft` and go on only if that finishes.
- Blur is what costs: backdrop-filter and large blur filters on many moving
  elements multiply the time and the memory. Prefer gradients, opacity and
  movement.
- One render at a time.

If a command fails with ERR_CONNECTION_REFUSED at localhost, this machine does
not let the session reach its own local server, and no setting of yours changes
that: say that video rendering is not available on this server yet and stop.
Do not retry and do not look for a way around it.

## 5. Hand it over

The person cannot open a file on this machine. Upload it and give the file
itself:

1. `files.create_upload_url` with `filename`, `size_bytes` (the exact byte
   length) and `mime_type` video/mp4.
2. PUT the file to the address it returns, with the headers it returns, if it
   returns any. A failed upload must fail the command:

```bash
curl -fsS -X PUT --data-binary @renders/NAME.mp4 -H 'Content-Type: video/mp4' 'UPLOAD_URL'
```

3. `files.complete_upload` with that `file_id`.

4. In an answer in the AI panel write the file inline, on a line of its own:
   `[📎 file:FILE_ID NAME.mp4]`. The panel plays it in place. To send it into a
   conversation use `messages.send` with `attachments` (the file's id).

If the first step is refused because your API key has limited data access,
upload the file in one request instead (a file under 95 MB). The key and the
address are the ones the DialogBrain channel uses: DIALOGBRAIN_TOKEN and
DIALOGBRAIN_API_URL in the environment, else in
~/.claude/channels/dialogbrain/.env. Never print the key. The answer's id is
the file's id:

```bash
curl -fsS -H "Authorization: Bearer $DIALOGBRAIN_TOKEN" -F 'file=@renders/NAME.mp4;type=video/mp4' "$DIALOGBRAIN_API_URL/api/files"
```

Say in one line what the film is (length, format) and ask what to change.
A change is an edit of the same project and a new render, not a new project.

## Do not

- Do not answer that video is switched off or needs a plan: that is about
  `videos.generate`, not about this.
- Do not paste a path on this machine or a link to a folder as the result.
- Do not run the `preview`, `share` or `publish` commands or the skills
  installer: nobody can open a preview on this machine, and the rest sends the
  person's material to another service.
