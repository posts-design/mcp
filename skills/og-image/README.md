# OG image

<p>
  <img src="examples/changelog.png" width="66%" alt="A dark OG image for the posts.design changelog: “Changelog” in large white type beside a list of the last four releases">
</p>

Made for our own changelog page, after OpenCode’s changelog image: a big title on the left, the latest releases on
the right.

Make the link preview image for a page on your site from real OG images on [posts.design](https://posts.design). Your
agent finds the ones closest to your product, picks one direction from them, and builds the image in your project with
your own colours, fonts and logo.

## Start

You need a free [posts.design](https://posts.design/signup) account. In
[Claude Code](https://claude.com/product/claude-code), open your site’s project and install the plugin:

```text
/plugin marketplace add posts-design/mcp
/plugin install posts-design@posts-design
```

Then run `/mcp`, choose posts.design and sign in, and ask:

```text
Make an OG image for [the page, such as the homepage or pricing]
```

In another agent, add the skill with `npx skills add posts-design/mcp --skill og-image` and add
`https://posts.design/mcp` to its MCP servers.

## What happens

1. Your agent reads your project: its colours, fonts, logo, the page’s title and any OG image it already has.
2. It finds up to five real OG images close to your product, your own brand’s first if posts.design has them, and
   picks one direction, naming the reference each idea comes from. It borrows their layout and keeps your logo, colours
   and words.
3. It builds a 1200×630 image with the page’s own title. In Next.js that’s an `opengraph-image.tsx`; in other
   frameworks, their own OG image route or a PNG with the right tags. It also sets `twitter:card` to
   `summary_large_image` so X shows the large card.
4. It looks at the image at timeline size, checks that the headline reads cleanly and nothing sits under X’s
   lower-left domain corner, and lists the references it used.

You deploy it. One image uses one to three posts.design credits.

## Needs

Your project, with the brand’s font files, its logo as SVG and a real screenshot of the product where you have them.
Without a screenshot, the image is set in type alone. Your agent asks before it installs a package or downloads a font.

The skill itself is [SKILL.md](SKILL.md).
