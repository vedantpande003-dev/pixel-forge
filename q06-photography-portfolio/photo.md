In real-world web development, every single condition in your assignment solves a practical problem related to user experience, browser performance, accessibility, and search engine visibility.

Here is how professional photographers' websites and real-world media-heavy pages use these exact concepts:

### 1. Preventing Page Jumps (`width` and `height`)

* **The Real-World Problem:** Photography portfolios use high-resolution images that take a second or two to download on mobile networks. Without `width` and `height` attributes, the browser doesn't know how big an image is until it finishes downloading. As images pop in, the text and buttons below them violently jump down the screen (a performance metric Google penalizes called **Cumulative Layout Shift**).
* **How Sites Solve It:** Developers always include the exact pixel dimensions (as plain numbers) in the HTML. Modern browsers use those two numbers to calculate the image's **aspect ratio** and reserve an invisible box of the exact right shape before the image even starts downloading.

### 2. Semantic Context vs. Accessibility (`<figure>`, `<figcaption>`, and `alt`)

* **The Real-World Problem:** A photo on a webpage needs two different types of text: one for people who *can't* see the image, and one for people who *can*.
* **How Sites Solve It:**
* **`alt` text (Accessibility & SEO):** Screen readers (software used by blind or visually impaired visitors) read the `alt` text out loud so the user knows what is in the frame. Search engine crawlers (like Google) also rely on `alt` text to index photos in Google Images, and users on slow connections see it when a file breaks. Because a screen reader already announces *"Graphic"* or *"Image"* before reading the text, starting with *"image of..."* is redundant.
* **`<figure>` and `<figcaption>` (Editorial Context):** Visible visitors don't need a caption telling them *"A brown dog sitting on grass"*—they can already see that. Instead, real portfolios use `<figcaption>` for context the camera can't show, such as the title of the piece, the location, the camera lens used, or the client name. Wrapping both in `<figure>` tells browsers and search engines that the caption officially belongs to that specific photo.



### 3. Cross-Browser Compatibility (`<video>` and multiple `<source>` tags)

* **The Real-World Problem:** Different browsers and devices support different video compression formats. Historically, Safari preferred `.mp4`, while Firefox and Chrome pushed open-source formats like `.webm`. If a site only uploaded one file type, visitors on certain phones or browsers would just see a broken black box.
* **How Sites Solve It:** Developers export the same video in two formats and list both inside `<video>` using `<source>` tags with exact MIME types (`video/mp4` and `video/webm`). The browser reads the list from top to bottom and plays the very first format it understands, ignoring the rest. The fallback text at the bottom acts as a safety net for outdated browsers or restricted corporate networks that block video players entirely.

### 4. Visual Polish & Autoplay Rules (`poster` and `autoplay muted loop`)

* **The Real-World Problem:** Two different types of videos exist on portfolio sites: **showcase reels** (that the user intentionally clicks to watch) and **ambient background loops** (short clips that add movement to the page).
* **How Sites Solve It:**
* **Showcase Videos (`controls` + `poster`):** Before a visitor hits play, a raw `<video>` tag might just show a blank black rectangle or an awkward blurry first frame. Real sites use the `poster` attribute to display a crisp, custom thumbnail image until the user clicks play.
* **Ambient Loops (`autoplay muted loop`):** Years ago, websites blasted loud autoplaying videos as soon as a tab opened, which annoyed users and drained mobile data. In response, Chrome, Safari, and Firefox updated their rules to **block all autoplaying videos that have audio**. Today, if a photographer wants a silent, cinemagraph-style video playing automatically on their page, developers *must* pair `autoplay` with `muted` (and usually `loop`) so browsers allow it to run smoothly without jarring the visitor.



### 5. Maintainable Codebase (Headings and Comments)

* **The Real-World Problem:** Real websites are rarely built by one person alone; another developer (or you, six months later) will eventually need to update the portfolio.
* **How Sites Solve It:** Grouping content under a single main `<h1>` and logical `<h2>` subheadings creates a clean outline that both screen readers and Google use to understand the page hierarchy. HTML comments act as signposts in the raw code so anyone editing the file can immediately find where the gallery ends and the video section begins.

---

**Next Step for Your Build:**
As you put your file together and open it in your browser, pay close attention to how the browser renders your broken placeholder paths. Take note of where your `alt` text shows up compared to your `<figcaption>`, and look at what the `<video>` boxes display when their source files don't exist—those visual clues will give you everything you need to write your explanation comment!





Here's a checklist you can copy into a notes file and tick off as you go.

**Before you start**
- [ ] Theme chosen (travel and landscape), with a photographer name and tagline
- [ ] Four photos downloaded, plus two videos (or placeholders)
- [ ] A `q06-photography-portfolio` folder, with the media either in the same folder or in subfolders such as `images/` and `videos/`
- [ ] File names lowercase with hyphens, no spaces

**Page basics**
- [ ] `!` + Tab skeleton, `lang="en"`
- [ ] `charset`, `viewport`, a meaningful `<title>` and a meta description
- [ ] Only one `<h1>`, with h2 sections after it and no skipped levels
- [ ] A comment above every section (header, hero, gallery, film, footer)

**Images (all four)**
- [ ] Each image is inside a `<figure>`
- [ ] Each figure has a `<figcaption>`
- [ ] Each `<img>` has `src`, `alt`, `width` and `height`
- [ ] `width` and `height` are numbers only, with no `px`
- [ ] The `alt` describes the photo, and it isn't the same text as the caption
- [ ] The `<figcaption>` sits at the start or end of the figure

**Video 1 (with controls)**
- [ ] `controls` and a `poster`
- [ ] Two `<source>` tags (mp4 and webm), each with `src` and `type`
- [ ] Fallback text after the sources, inside the `<video>` tags

**Video 2 (looping background)**
- [ ] `autoplay`, `muted` and `loop`, with `muted` always alongside `autoplay`
- [ ] Decided on purpose whether it gets `controls`
- [ ] `playsinline` added if you test on a phone

**The tricky part**
- [ ] A comment explaining why `alt` matters for accessibility and for SEO
- [ ] The same comment says what happens when an image fails to load
- [ ] No `--` anywhere inside any comment

**Finish**
- [ ] Open the page and check that each missing image shows its alt text
- [ ] Check that the video fallback text appears when a video can't play
- [ ] Validate at validator.w3.org with zero errors
- [ ] Remove anything you copied from another site's code
- [ ] Add a line to your notes file about what you learned
- [ ] Upload the folder

**Mistakes from earlier questions to check for**
- Don't wrap a list or a block element in a `<p>`.
- Don't put anything inside a list except `<li>` items.
- `href` values must match `id` values exactly if you add any links.
- `target` goes on `<a>`, never on `<img>`.
- Don't hotlink to someone else's files. Use your own local copies.

Paste your first draft when it's ready and I'll go through it with you.