# posts.design for Claude

Plan a launch post from real ones. This plugin connects Claude to [posts.design](https://posts.design), a hand-picked
gallery of launch posts, OG images and X headers from top brands, and adds eight skills that turn what Claude finds into
a direction, brief, caption, OG image, X header or beat-by-beat launch video plan.

## Account and plans

You sign in with a posts.design account through OAuth. Creating one is free.

- **Free:** 100 credits a month. Search, references, captions, OG images, X headers and brand audits all work. One video a
  month opens in full: its breakdown, scenes, frames and clips.
- **Pro and Team:** 1,000 credits a month on Pro and 1,250 on Team, breakdowns and scene tools for any video, full launch
  playbooks and collections. Team collections can be shared with a public, read-only link.

A tool that needs a plan says so when you reach it.

## Set up

1. Add the plugin in Claude.
2. Connect the posts.design connector from the plugin's connectors, then sign in.
3. In Claude Code, run `/mcp`, choose posts.design and sign in.

Ask Claude to call `get_my_access` to see your plan and credits left. If the connection drops, reconnect and sign in again.

## Skills

Claude picks a skill when your request fits, or you run one as a slash command, such as `/posts-design:launch-brief`.

| Skill | Try asking |
|---|---|
| launch-references | “Find launch references for my invoicing app’s funding announcement” |
| competitor-audit | “How does Linear launch features?” |
| launch-video-direction | “Plan a 30-second launch video for my app” |
| launch-brief | “Turn ‘a bold launch video for our API’ into a brief” |
| launch-copy | “Write the launch tweet for our new recurring invoices” |
| og-image | “Make an OG image for our pricing page” |
| x-header | “Design an X header for @yourbrand” |
| creative-process | “Walk me through designing our launch post from a blank page” |

Video skills read a video’s stills, captions and pacing. Where Claude can’t open image links, it works from covers,
captions and pacing and says it hasn’t seen the stills. For OG images and headers, run those skills in your project, or
give Claude the brand’s font files, its logo as SVG and a real screenshot of the product.

## Tools

| Tool | What it does | Plan |
|---|---|---|
| `search_references` | Search the published library by what you’re making. Filters by format, category, style, colour and brand, with one numbered picture of the page’s covers | Free |
| `get_reference` | Open one post, OG image or X header: attribution, dates, classification and all its media links, plus a video’s stills at its shot changes | Free |
| `get_trends` | What is rising in launch posts, with the most-viewed posts to open | Free |
| `list_playbooks` | List the formats for a launch video or a raise announcement, with when to use each and its runtime | Free |
| `get_my_access` | Show what this connection may read and how many credits are left | Free |
| `search_saved_references`, `get_saved_reference`, `get_saved_asset` | Search your saves, open one, read one of its assets | Free |
| `save_reference`, `unsave_reference` | Save a reference to your Saves, or remove it, when you ask | Free |
| `report_problem` | Opt-in: send posts.design a one-line report about a tool that failed, misled Claude or lacked what you asked for. Sent only when you ask or say yes when Claude offers | Free |
| `get_video_breakdown`, `get_video_scenes`, `get_scene_frames`, `get_scene_clip` | How a video is directed, its scenes, stills across a scene, a short silent clip of a scene | One video a month on Free; any video on Pro or Team |
| `get_playbook` | One launch format in full: beat sheet with timings, checks and real launches to study | Pro or Team |
| `list_collections`, `get_collection`, `create_collection`, `rename_collection`, `add_to_collection`, `remove_from_collection` | Read and change your collections, when you ask | Pro or Team |
| `share_collection`, `unshare_collection` | Make a team collection’s public, read-only link, or turn it off, when you ask | Team |

A credit is one request: a search, a page of results, a post, a breakdown or a saved item. Repeating a request, a failed
request, `get_my_access` and `list_playbooks` are free, and so is downloading media from returned links. Credits reset on the 1st of each
month (UTC).

## What it sends and stores

- **Sign-in** asks for three permissions: `references:read`, `saved:read` and `saved:write`.
- **Changes** happen only when you ask: saving and removing references, and creating, renaming, adding to and taking
  references out of collections. With a team, Claude can also make a team collection’s public link or turn it off. It can’t
  post, pay, or delete a collection or your account. posts.design keeps a 90-day record of each change (the tool, target and time). On Free, it also records which video you
  opened in full each month, until you delete your account.
- **Searches:** the words Claude searches with are used only to find results and are not saved. To make an identical
  repeat free, posts.design keeps a hashed fingerprint of each request, not its words. Per account, it counts tool
  calls, credits spent and which library posts are shown and opened (plus anonymous totals like word count and whether
  a search matched) to track credits and improve results.
- **Problem reports:** opt-in, sent only when you ask for one or agree when Claude offers (nothing is sent by default).
  When you choose to send one, the type of problem, the tool and a one-line summary the agent is asked to write without
  your words or files reach posts.design and are kept with your account for 90 days. Up to 5 bug-report summaries a day
  are also forwarded to posts.design on Telegram.
- **Links:** links to posts.design pages in results go through posts.design/m/ and open the page with `utm_source=mcp`, so
  visits that come from Claude can be counted.
- **Your data:** [privacy policy](https://posts.design/privacy) and [terms](https://posts.design/terms).

## Troubleshooting and contact

- **Not connected or asked to sign in:** connect the posts.design connector again and sign in.
- **`quota_exhausted`:** this month’s credits are used. They reset on the 1st (UTC).
- **`rate_limited`:** an account makes up to 20 requests a minute, 4 at a time. Wait the time the result gives, then retry.
- **Anything else:** open an [issue](https://github.com/posts-design/mcp/issues). For access, correction or deletion of your
  data, email legal@posts.design.

## Licence

The plugin’s files are MIT licensed (see `LICENSE`); the posts.design name and logo are not. `launch-brief` is adapted from
Stewdio’s [blank-page](https://github.com/StewdioAI/blank-page) skill, MIT, with its notice in
`skills/launch-brief/LICENSE-blank-page.txt`. The posts in the library belong to their authors.
