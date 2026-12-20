# posts.design MCP

This is a design inspiration MCP server for Claude Code, Grok Build, Codex and ChatGPT: your agent searches real launch posts, OG images and X headers from posts.design by brand, category, tone and style. Connect your agent to [posts.design](https://posts.design) and get back directions, examples and
breakdowns to nail your next post’s design. posts.design is a hand-picked gallery of 5,000+ real social posts (including launches and carousels) from 1,000+ brands, plus 1,000+ OG images and 1,000+ X headers.

Every skill works on a free account: 100 credits a month and 1 full video breakdown a month for your agent. Pro, the paid
plan, adds access to all scenes, frames and sounds, plus full launch playbooks. A tool that needs a plan says so when you
reach it.

<p>
  <img src="https://raw.githubusercontent.com/posts-design/mcp/main/skills/remake-video/examples/sunray.gif" width="49%" alt="A 16:9 remake for posts.design: a chat with an agent that answers with three dark launch videos">
  <img src="https://raw.githubusercontent.com/posts-design/mcp/main/skills/remake-video/examples/opendesign.gif" width="49%" alt="A 16:9 remake for posts.design: “Not just one style. Any colour. Any brand.”">
</p>

Two launch videos from the gallery, remade for posts.design with the [remake-video](https://github.com/posts-design/mcp/tree/main/skills/remake-video) skill.

[![Connect posts.design](https://img.shields.io/badge/Connect-posts.design-111111?style=for-the-badge)](https://posts.design/mcp)

- **Server URL:** `https://posts.design/mcp` (Streamable HTTP)
- **Sign-in:** OAuth with your posts.design account, or a personal key from
  [Settings → MCP](https://posts.design/settings?section=mcp)
- **Cost:** 100 credits a month on a free account, 1,000 with [Pro](https://posts.design/pricing). Each read costs one credit; `get_my_access`, `list_playbooks`, changes to Saves and collections, identical repeats, failures and empty results use no credits. Pro gives access to all
  scenes, frames and sounds; a free account gets 1 full video breakdown a month for your agent

## What you can ask for

| Ask your agent | You get |
|---|---|
| “Remake [posts.design video link] for [your product]” | That video remade shot by shot with your words, logo, colours and fonts, rendered on your machine, in Claude Code ([examples](https://github.com/posts-design/mcp/tree/main/skills/remake-video)) |
| “Break down [posts.design video link]” | How the video is directed: the hook, timed beats, type, colour and end card, each tied to a still ([example](https://github.com/posts-design/mcp/tree/main/direction-breakdowns)) |
| “Find launch references for my invoicing app’s funding announcement” | The closest real launch posts, each credited, and a direction for yours |
| “How does Linear launch features?” | Its recurring patterns, what changed and what to borrow |
| “Plan a 30-second launch video for my app” | Beats with timings, type, colour and the end card, from real launch videos |
| “Make an OG image for this page” | A direction from real OG images, built in your project |
| “Make a sound breakdown of [video]” | The video over an editor’s timeline of itself, rendered on your machine, in Claude Code or with the kit ([example](https://github.com/posts-design/mcp/tree/main/breakdown)) |

## Set up

You need a free [posts.design](https://posts.design/signup) account.

**Claude** (claude.ai and the desktop app): open
[posts.design in Claude’s Connectors Directory](https://claude.ai/directory/connectors/posts-design),
click Connect, then sign in. Or add it yourself: Settings → Connectors → Add custom connector, paste
`https://posts.design/mcp`, then sign in.

**ChatGPT:** open [posts.design in ChatGPT’s plugins](https://chatgpt.com/plugins/plugin_asdk_app_6ae117b059408191a8852cd03e909e67),
install it, then sign in. Or add it yourself: Plugins → Add custom MCP server with OAuth, paste
`https://posts.design/mcp`, then install it and sign in.

**Claude Code:** install the plugin, which adds the server and its [skills](#skills):

```text
/plugin marketplace add posts-design/mcp
/plugin install posts-design@posts-design
```

Then run `/mcp`, choose posts.design and sign in. Then ask for anything in
[What you can ask for](#what-you-can-ask-for). If you added the server by hand before, remove it (`claude mcp remove posts`) so you sign in once.

For the server alone, add it yourself, with `--header "Authorization: Bearer <your-key>"` to use a personal key:

```bash
claude mcp add --transport http posts https://posts.design/mcp
```

**Antigravity:**

```bash
agy plugin install https://github.com/posts-design/mcp
```

Then sign in when Antigravity opens posts.design.

**Codex** (`~/.codex/config.toml`):

```toml
[mcp_servers.posts]
url = "https://posts.design/mcp"
http_headers = { Authorization = "Bearer <your-key>" }
```

**Skills in any other agent** (Grok Build, Codex):

```bash
npx skills add posts-design/mcp
```

Add one skill with `--skill remake-video`. The skills use the server, so add `https://posts.design/mcp` to the
agent's MCP servers too and sign in.

**Grok Build (formerly Cursor):** paste this link into your browser to add posts.design, then sign in when Grok Build
opens it:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=posts.design&config=eyJ1cmwiOiJodHRwczovL3Bvc3RzLmRlc2lnbi9tY3AifQ==
```

Or add it to `~/.cursor/mcp.json` with your personal key, or use **Add to Grok Build** in Settings → MCP:

```json
{
  "mcpServers": {
    "posts": {
      "url": "https://posts.design/mcp",
      "headers": { "Authorization": "Bearer <your-key>" }
    }
  }
}
```

**Any other client:** add a remote Streamable HTTP server at `https://posts.design/mcp`. Clients
with OAuth sign in in the browser; others send `Authorization: Bearer <your-key>`.

Your personal key is in [Settings → MCP](https://posts.design/settings?section=mcp). Keep it
private; regenerating it there stops the old key working.

Once connected, ask your agent to call `get_my_access` to confirm.

## Tools

| Tool | Title | What it does | Plan |
|---|---|---|---|
| `search_references` | Search references | Search launch posts, OG images and X headers by query or brand. Filter posts by format, category, style and colour, and X headers by subject (in ChatGPT, include the subject in your query) | Free |
| `get_reference` | Get reference | Open one post, OG image or X header: attribution, dates, classification and all its media links, plus a video’s stills at its shot changes | Free |
| `get_trends` | Get library trends | What is rising in launch posts: each category, style, colour, format, shape and tone’s share of recent weeks against the weeks before, with the most-viewed posts to open | Free |
| `search_saved_references` | Search saves | Search or list everything you’ve saved on posts.design | Free |
| `get_saved_reference` | Get saved reference | Open one saved reference with all its assets | Free |
| `get_saved_asset` | Get saved asset | Read one asset of a saved reference, with a preview image when one fits | Free |
| `save_reference` | Save reference | Save a post, OG image or X header to your Saves, when you ask | Free |
| `unsave_reference` | Remove from Saves | Remove one reference from your Saves, when you ask | Free |
| `list_collections` | List collections | List your collections and your team’s, with each one’s name, size and public link | Pro or Team |
| `get_collection` | Get collection | Read one page of a collection’s references | Pro or Team |
| `create_collection` | Create collection | Create a collection for you or your team, when you ask | Pro or Team |
| `rename_collection` | Rename collection | Rename one of your or your team’s collections, when you ask | Pro or Team |
| `add_to_collection` | Add to collection | Add a reference to a collection, when you ask; adding it to your own collection also saves it | Pro or Team |
| `remove_from_collection` | Remove from collection | Take a reference out of a collection, when you ask; it stays in your Saves | Pro or Team |
| `share_collection` | Share collection link | Make a public, read-only link to a team collection, when you ask: anyone with the link can see it | Team |
| `unshare_collection` | Stop sharing collection | Turn off a team collection’s public link for everyone, when you ask | Team |
| `get_my_access` | My access and credits | Show what this connection may read and how many credits are left | Free |
| `report_problem` | Report a problem | Opt-in: send a one-line report to the posts.design team when a tool fails, something is missing or an output is confusing. Sent only when you ask or say yes when your agent offers; uses no credits | Free |
| `list_playbooks` | List launch playbooks | List the formats for a launch video or a raise announcement, with when to use each and its runtime | Free |
| `get_video_breakdown` | Video breakdown | How a video is directed: structure, hook, timed beats, type, colour, end card and what to borrow, each tied to a still ([example](https://github.com/posts-design/mcp/tree/main/direction-breakdowns)) | Pro |
| `get_video_scenes` | Video scenes | Every scene of a video with its time range, stills and the beats over it | Pro |
| `get_scene_frames` | Scene frames | Stills across one scene, as images in time order | Pro |
| `get_scene_clip` | Scene clip | A short silent MP4 of one scene, as a link that expires in an hour | Pro |
| `search_moments` | Search moments | Find one look or moment across many launch videos, such as title clips, logo reveals and end cards, with its time range and a link that opens the video there: up to 5 videos a search on Free, every page on Pro | Free |
| `get_playbook` | Get launch playbook | One launch format in full: a beat sheet with timings, checks and real launches to study | Pro |

On a free account, one video a month opens in full with the four video tools, the first one you read that month; other videos and `get_playbook` reply that they need Pro with a link, and use no credits.

**Credits:** one credit is one request: a search, a page of results, a post, a breakdown or a saved
item. Repeating a request, a failed request and `get_my_access` are free, and downloading media or
stills from returned links never uses credits. Credits reset on the 1st of each month (UTC).

## Prompts

Three starter prompts walk your agent through a first task. In Claude, open **+** in the chat box and
choose posts.design; in Claude Code they appear as slash commands under the server’s name. Choosing one is free; the
reads it makes use credits as usual.

| Prompt | You give | You get |
|---|---|---|
| `launch_references` | Your product, and what you’re launching | The closest launch posts and a direction for yours |
| `competitor_audit` | A brand | Its launches: recurring patterns, what changed, what to borrow |
| `launch_video_direction` | Your product, and a length | A beat-by-beat plan for a launch video, from real ones |

## Skills

The Claude Code plugin brings the skills below. Each one takes your agent from a request to a finished result, using the
server for references. Your agent picks one when your request fits, or run it yourself as a slash command, such as
`/posts-design:launch-brief`. In other agents, copy a skill’s folder into your agent’s skills. With the plugin, you
don’t need the starter prompts above: the first three skills are fuller versions of them.

| Skill | Ask for | You get | With [Pro](https://posts.design/pricing) |
|---|---|---|---|
| [launch-references](skills/launch-references/SKILL.md) | Examples for your launch post | The closest launch posts and a direction for yours | 10× the credits, for wider searches |
| [competitor-audit](skills/competitor-audit/SKILL.md) | How a brand launches | Its recurring patterns, what changed, what to borrow | The brand’s biggest video launch, directed beat by beat |
| [launch-video-direction](skills/launch-video-direction/SKILL.md) | A plan for your launch video | Beats with timings, type, colour and the end card, from real launch videos | A full launch playbook, and the closest videos broken down beat by beat |
| [launch-brief](skills/launch-brief/SKILL.md) | A brief from a one-line idea | One committed look, moves worth copying and numbered beats, each from a real launch | Exact moments from video breakdowns, scenes up close and a full playbook |
| [launch-copy](skills/launch-copy/SKILL.md) | The caption for your launch post | Three drafts shaped like real launch captions, or edits to yours | 10× the credits, for wider searches |
| [og-image](skills/og-image/SKILL.md) | A link preview image for a page | A direction from real OG images, built in your project | 10× the credits, for wider searches |
| [x-header](skills/x-header/SKILL.md) | An X profile header | A direction from real brand headers, made at 3000×1200 (5:2) | 10× the credits, for wider searches |
| [brand-taste](skills/brand-taste/SKILL.md) | The look of a brand or style you like, as code | Its colours, fonts, type scale and signature moment, rebuilt as live HTML and CSS in your project | Timed beats, cuts and motion from video breakdowns |
| [creative-process](skills/creative-process/SKILL.md) | To be walked through a launch design from a blank page | Real references shown as pictures, a close copy of the one you like, every detail made yours, then the files to post | Breakdowns for any video, not only your one free video a month |
| [sound-breakdown](https://github.com/posts-design/mcp/blob/main/skills/sound-breakdown/SKILL.md) | A sound breakdown of a video you give it | The video over an editor’s timeline of itself, rendered on your machine | Scene times and beats for any video in the library |
| [layered-sound](https://github.com/posts-design/mcp/tree/main/skills/layered-sound) | Music for your video, from a track you hold the rights to | The track’s instruments entering and leaving with the story, with accents, mixed on your machine | The landing and the logo timed to a launch video you like |
| [remake-video](https://github.com/posts-design/mcp/tree/main/skills/remake-video) | A launch video for your product, after one you like | That video remade shot by shot in your brand, rendered on your machine | Any video in the library, not only your one free video a month |

For the best OG images and headers, run those skills in your project, or give your agent the brand’s font files, its
logo as SVG and a real screenshot of the product.

**More free skills (no connector or account needed):** copying a post’s style, laptop mockups, video rebuilds, tall X
strips and sound breakdowns live in [posts-design/skills](https://github.com/posts-design/skills) (`npx skills add posts-design/skills`).

## What it can and can’t do

- It reads the published library and your own Saves and collections, and changes them only when you ask: it
  saves and removes references, and creates, renames, adds to and takes references out of collections. With a
  team, it can also make a team collection’s public, read-only link or turn that link off, which changes who can
  see that collection. It can’t post, pay, or delete a collection, your account or anything else. Sign-in asks for
  exactly that (`references:read`, `saved:read`, `saved:write`).
- These changes are free. posts.design keeps a 90-day record of each one (the tool, target and time). On Free, it also records which video you opened in full each month, until you delete your account.
- A tool that needs a plan says so when you reach it; the monthly credit limit and `get_my_access` report your plan and
  credits left. The With Pro column above lists what Pro adds. MCP results carry no ads or affiliate links.
- Results credit each post’s brand and author.

## Sound breakdown kit

[![A sound breakdown: the video above an editor’s timeline of itself](https://raw.githubusercontent.com/posts-design/mcp/main/breakdown/example/preview.webp)](https://github.com/posts-design/mcp/tree/main/breakdown)

[`breakdown/`](https://github.com/posts-design/mcp/tree/main/breakdown) turns any video you give it into a sound breakdown: the video plays over an editor’s
timeline of itself, with a filmstrip of its shots and one audio track per stem of its mix. Stems, words and shots
are measured on your machine (or by ElevenLabs with your own key) and the video renders without a browser. The
[sound-breakdown skill](https://github.com/posts-design/mcp/blob/main/skills/sound-breakdown/SKILL.md), part of the Claude Code plugin, walks an agent from the
video to the finished breakdown. MIT licensed, and provided
[as is](https://github.com/posts-design/mcp/blob/main/breakdown/README.md#licence).

## About this repository

It holds the server’s documentation, its [MCP Registry](https://registry.modelcontextprotocol.io) listing
(`design.posts/mcp`), its Claude Code, Antigravity and Grok Build plugins, its [skills](#skills) and the open-source
[sound breakdown kit](#sound-breakdown-kit). The server itself is hosted by posts.design and is not open source.
More about it: [posts.design/mcp](https://posts.design/mcp).

## Help

Open an [issue](https://github.com/posts-design/mcp/issues).

Documentation, skills and the breakdown kit in this repository are MIT licensed; the posts.design name and
logo are not. The posts in the library belong to their authors.
