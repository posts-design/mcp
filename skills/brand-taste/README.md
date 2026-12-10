# Brand taste

Turn a look you like into code your agent can build from. Name a brand or style on
[posts.design](https://posts.design), or give it a website, an image or a video. Your agent measures it and writes one
page of that taste: the colours, fonts and type scale, its signature visual moment, and live HTML and CSS pieces ready
to reuse.

## Start

You need [Claude Code](https://claude.com/product/claude-code) and a free [posts.design](https://posts.design/signup)
account (for brand and style lookups on posts.design).

```text
/plugin marketplace add posts-design/mcp
/plugin install posts-design@posts-design
```

Then run `/mcp`, choose posts.design and sign in, and ask:

```text
Extract the taste of [a brand] from posts.design
```

```text
Extract the taste of dark editorial launch posts
```

```text
Extract the taste of [a website, an image or a video]
```

## What happens

1. Your agent finds the brand’s launch posts, OG images and X headers on posts.design, or 2 or 3 posts in the look you
   named, and opens the strongest.
2. It measures them: colours sampled from each post, on-image text, stills from videos, and for a website, the fonts,
   colours, spacing and motion the page uses.
3. It writes `taste/<name>/index.html`: CSS variables, 3 to 6 rules with exact numbers, and 6 to 14 live code pieces,
   ending with an Application piece the source never had, built in its taste.
4. It checks each piece against the source and fixes what’s off, then tells you how to build with it:
   `use the taste in taste/<name> to build …`.

Every piece is new work in the source’s style. The source’s logo, photos and words never appear, apart from one
comparison image kept beside the page and ignored by git. The page lists each posts.design reference it used, with its
link and original source.

## Needs on your machine

Node.js 18 or later and any Chromium browser (Chrome, Edge, Brave or Chromium) to measure websites and images
exactly. Without them, your agent reads the values from the CSS and by eye, and says which.

## Credit

Adapted from [extract-taste](https://github.com/ibelick/skills/tree/main/skills/extract-taste) by Julien Thibeaut,
MIT License ([notice](LICENSE-extract-taste.txt)). `measure.mjs` and `canvas/` keep their original code, with credit
headers added.

The skill itself is [SKILL.md](SKILL.md).
