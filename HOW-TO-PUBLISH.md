# How to publish a new post

The site is a Jekyll site hosted on GitHub Pages. Every essay, project update, archive entry, or product is just a Markdown file in the `_posts/` folder. Add a file, push it (or save it through GitHub's website), and the site rebuilds itself automatically in about a minute — no HTML, no local tools required.

## Adding a post through GitHub (no local setup)

1. Go to the repo on github.com, open the `_posts` folder.
2. Click **Add file → Create new file**.
3. Name it `YYYY-MM-DD-a-short-slug.md` (the date matters — it controls sort order; the slug just becomes part of the filename, not the URL).
4. Paste in one of the templates below, fill in your content, and commit directly to `main`.
5. Refresh [countylinehq.com](https://countylinehq.com) in a minute or two.

## The front matter fields

Every post starts with a block like this, between two `---` lines:

```yaml
---
title: Your Title Here
type: Essay
section: articles
permalink: /articles/your-title-here/
excerpt: "One sentence — shows up in card previews across the site."
---
```

- **title** — shown everywhere the post appears.
- **type** — the label shown on cards: `Essay`, `Project`, `Archive`, or `Product`.
- **section** — which index page it belongs to and where the "Back to ___" link goes: `articles`, `projects`, `archives`, or `products`. Must match `type` sensibly (essays → articles, etc.).
- **permalink** — the post's URL. Keep it under the matching section, e.g. `/articles/...`, `/projects/...`, `/archives/...`, `/products/...`. Must be unique across the whole site.
- **excerpt** — the short blurb used in listing cards and the home page. Keep it to one sentence.

Everything after the second `---` is the body — write it as plain Markdown (paragraphs, `**bold**`, `[links](url)`, lists, etc.).

## How the home page picks posts

The home page fills itself in from your posts every time the site rebuilds — there's nothing to flag or edit. It has three sections, and no post or photo ever shows up in more than one of them:

1. **Recently** — one big banner for your newest post that is *not* an archive entry (so any essay, project or product). Publish a new essay and it takes this spot.
2. **Latest Articles** — the 3 newest `section: articles` posts, not counting whichever one is on the banner. When a new essay takes the banner, the previous one slides into this row and the oldest of the three drops off.
3. **More from CountyLine** — 6 tiles picked at random each time someone loads the page, from every other post on the site (archives, older essays, projects, products). It skips anything already shown above, including archive photos that reuse the same image as the banner or an article card, and it favors tiles the visitor didn't see last time.

So what matters for the home page is just the post's **date** (newest wins) and its **section** (archives never take the banner or the article row).

### Optional fields

- **visual: t1** through **t6** — picks one of six built-in gradient backgrounds for the post's visual banner and its tiles on the Archives page and home page (only used when there's no `image`). Cycle through `t1`–`t6` for variety; there's no need to keep them unique.
- **tag: "Some short label"** — projects only. Overrides the mono label shown on the Projects page (e.g. "Channel build-out") instead of just showing "Project".
- **issue: "Volume 1 - Issue 1"** — shows a small reference number next to the type label at the top of the post (e.g. "ESSAY · VOLUME 1 - ISSUE 1"). Optional; appears at the top of the post and on its home page banner, card or tile. On archive entries, use the same `issue` as the essay they belong to.
- **image: /assets/images/your-photo.jpg** — a real photo for this post. When set, it replaces the `visual` gradient everywhere this post's thumbnail shows up: the Articles listing row, the Archives grid tile, the home page, and the post's own banner (unless `gallery` is also set, see below). See "Adding photos and videos" below.
- **credit: "Name"** — who took or made the photo. Shown as a small "Credit: Name" line under the image on its page. Add **credit_url:** with a link (their site, Instagram, the source) to make the name clickable. On Archive items the photo is always shown whole, never cropped, inside a frame that's the same size on every item.
- **gallery: [list of image paths]** — a scrollable photo album at the top of the post, in place of the single banner. See "Adding photos and videos" below. Keep `image:` set too (pick one photo from the set) so the post still has a real thumbnail on Articles/Archives listings, which don't use `gallery`.

## Adding photos and videos

**A thumbnail / banner photo for the whole post:** upload the image file to the repo, then point `image:` at it in front matter.

1. On github.com, open the `assets/images` folder (create it if it doesn't exist yet: **Add file → Upload files**, then type `assets/images/` as part of the path before dropping the file in).
2. Drag your photo in and commit. Note the path it ends up at, e.g. `assets/images/two-truths-01.jpg`.
3. In the post's front matter, add:
   ```yaml
   image: /assets/images/two-truths-01.jpg
   ```
   (Note the leading `/`.) This becomes the post's thumbnail on the Articles/Archives listings, its home page banner, card or tile, and the banner image at the top of the post itself — no `visual: tN` needed once `image` is set.

**A scrollable photo album at the top of the post:** upload all the photos the same way, then list them under `gallery:` in front matter, one per line:
```yaml
image: /assets/images/two-truths-01.jpg
gallery:
  - /assets/images/two-truths-01.jpg
  - /assets/images/two-truths-02.jpg
  - /assets/images/two-truths-03.jpg
```
This replaces the single banner with a horizontally-scrollable filmstrip the reader can drag or click through with arrows. Keep `image:` set to one of the same photos so listings elsewhere on the site still have a thumbnail.

**Photos inside the article body** (in addition to, or instead of, the banner): just use normal Markdown image syntax anywhere in the post body, after uploading the file the same way:
```markdown
![A description of the photo](/assets/images/two-truths-02.jpg)
```
It'll appear inline, full-width, with a thin border matching the site's style.

**Videos:** for anything beyond a quick clip, upload it to YouTube or Vimeo (unlisted works fine if you don't want it public there) and embed it in the post body with:
```html
<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID" allowfullscreen></iframe>
</div>
```
That `video-embed` wrapper is already styled site-wide to size the video responsively — just drop it in wherever you want the video to appear in the body. (Get `YOUR_VIDEO_ID` from the YouTube share/embed link, not the regular watch URL.)

## Templates

**Essay** (`_posts/2026-09-01-my-new-essay.md`):
```yaml
---
title: My New Essay
type: Essay
section: articles
permalink: /articles/my-new-essay/
excerpt: "One sentence describing it."
visual: t3
---
Your essay text goes here, in plain Markdown paragraphs.
```

**Project update** (`_posts/2026-09-01-project-name.md`):
```yaml
---
title: Project Name
type: Project
tag: "Video series"
section: projects
permalink: /projects/project-name/
excerpt: "What it is, one sentence."
---
More detail about the project, in Markdown.
```

**Archive / visual entry** (`_posts/2026-09-01-archive-name.md`):
```yaml
---
title: Archive Name
type: Archive
section: archives
permalink: /archives/archive-name/
excerpt: "One line about this set."
visual: t5
---
Optional short caption text.
```

**Product** (`_posts/2026-09-01-product-name.md`):
```yaml
---
title: Product Name
type: Product
section: products
permalink: /products/product-name/
excerpt: "What it is, one sentence."
---
Description, pricing notes, whatever you want on the page.
```

## Everything else

Site-wide design (colors, fonts, layout) lives in `assets/css/style.css` and `_layouts/`. The listing pages (`articles.html`, `archives.html`, `projects.html`, `products.html`) and the home page (`index.html`) pull posts in automatically — you shouldn't need to touch them when adding routine content. If you want a structural or design change, that's still a "come talk to Claude" task.
