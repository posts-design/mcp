# X header

<p>
  <img src="examples/posts-design.jpg" width="100%" alt="A dark X header for posts.design: a sphere of launch posts from the library">
</p>

Our own X header: a sphere of launch posts from the library.

Make the header for your X profile from real brand headers on [posts.design](https://posts.design). Your agent finds
the ones closest to your product, picks one direction from them, and makes a 3000×1200 PNG with your own colours,
fonts, logo and words.

## Start

You need a free [posts.design](https://posts.design/signup) account. In
[Claude Code](https://claude.com/product/claude-code), install the plugin. Run it from your product’s project if you
can, so your agent finds the brand files there:

```text
/plugin marketplace add posts-design/mcp
/plugin install posts-design@posts-design
```

Then run `/mcp`, choose posts.design and sign in, and ask:

```text
Make an X header for [@youraccount]
```

Say what it should show: the product, a launch, a line you use, or the brand alone. In another agent, add the skill
with `npx skills add posts-design/mcp --skill x-header` and add `https://posts.design/mcp` to its MCP servers.

## What happens

1. Your agent takes your colours, fonts and logo from your project, and asks only for what it can’t find there.
2. It finds three to five real brand headers close to your product, your account’s current one first if posts.design
   has it, and picks one direction, naming the reference each idea comes from. It borrows their layout and keeps your
   logo, colours and words.
3. It makes the header at 3000×1200 (5:2), the shape X shows on the web and in its apps, using only your own copy and
   keeping text and logo clear of the edges X crops and the corner your profile photo covers.
4. It renders the PNG, looks at it whole and at phone size, and lists the references it used.

You upload it: your agent never changes your profile. One header uses one or two posts.design credits.

## Needs

The brand’s font files, its logo as SVG and a real screenshot of the product where you have them; without a
screenshot, the header is set in type alone. To render the PNG, your agent uses what your project or machine already
has, such as ImageMagick or a headless browser. With none, it asks once before adding `satori` and `@resvg/resvg-js`
in a temporary folder.

The skill itself is [SKILL.md](SKILL.md).
