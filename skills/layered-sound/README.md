# Layered sound

| Video | What plays |
| --- | --- |
| 0–2 s | the synths alone |
| 2–8 s | hi-hats join |
| 8 s, “COPY PROMPT” | kick and bass come in, with a sub hit |
| 20–24 s, “Copy. Paste. Launch.” | kick and bass step out |
| 24 s, the logo | a sting over the track’s closing chord |

How we scored our own Copy prompt video, 26 seconds, with an electro house track at 120 BPM.

Give your agent a video and a music track you made or hold the rights to, and it scores the video in layers. The
track’s instruments enter and leave with the story, with a hit on the video’s turn and a sting on the logo. It runs on
your machine, and the mix is made for phone speakers.

## Start

In [Claude Code](https://claude.com/product/claude-code), install the posts.design plugin:

```text
/plugin marketplace add posts-design/mcp
/plugin install posts-design@posts-design
```

Then ask:

```text
Score [your video] with [your track]
```

If you have your own hit and sting sounds, say where they are. In other agents, copy this skill’s folder into your
agent’s skills.

## What happens

1. Your agent asks where the track is from, and which accents to use: your own sounds, ones made with ElevenLabs on
   your key, or none.
2. It finds the track’s bars and the video’s cuts, and proposes two moments: the turn, where kick and bass come in,
   and the logo. With posts.design [Pro](https://posts.design/pricing), or your one free video, it can place them
   where a launch video you like places them.
3. It splits the track into its instruments and mixes them to the video. A voice-over stays on top: the music dips
   while anyone speaks.
4. You get the video with its new sound at −16 LUFS (or the loudness you choose), which seconds of your track play
   where, and how much a phone speaker loses.

Use only music you made or hold the rights to, cleared for commercial use on every network you post to. To visualize a
video’s sound on a timeline, use [sound-breakdown](../sound-breakdown/SKILL.md).

## Needs on your machine

Node.js 20.9 or later, FFmpeg and Python 3.10 or later. Splitting the track locally with SCNet downloads about 1.2 GB
the first time and takes about 8 minutes per minute of music; ElevenLabs does it with nothing to install, on your
own key. Your agent tells you what it will install and asks first.

The skill itself is [SKILL.md](SKILL.md); the command is `layer.mjs` in the [breakdown kit](../../breakdown/).
