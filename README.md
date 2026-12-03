<https://www.kuriwaki.github.io>, rerouted to <https://www.shirokuriwaki.com>

## Preview the teaching blog

From this repository's directory, run:

```bash
bundle exec jekyll serve --safe --config _config.yml,_config_preview.yml --host 127.0.0.1 --port 4000
```

Open <http://127.0.0.1:4000/blog-teaching/>. The preview rebuilds when you edit a post, layout, or stylesheet. Restart the command after changing configuration. Press Control-C to stop it. If dependencies are missing, run `bundle install` first.

The preview settings supply a site description locally so the GitHub metadata plugin does not need to fetch it from GitHub. Both the preview and the live site hide future-dated posts by default. To preview a scheduled post early, add `--future` to the preview command.

## Add a blog post

The page shows posts newest first. "About the class" and "About Tina" links in the sidebar lead to their introductory posts. The sidebar also contains the blog title, description, and a reverse-numbered list of up to ten newest posts: the newest post has the highest number and the earliest post has number 1. Its "All Posts" heading links to the blog landing page. The list shows each post's `short_title` when available and otherwise uses the full title; the full title appears on hover. The post list updates automatically and highlights the current post. Short posts appear in full; longer posts show a preview of up to 100 words and a "Read more" link. Individual post pages always show the full title and text.

The search field above the posts filters the list as readers type, matching titles, summaries, and full post text regardless of capitalization. Keywords match inside words by default; `AI` matches only as a whole word. Add other exceptions to `wholeWordPatterns` in `assets/js/blog-teaching-search.js`. Every keyword must match, and matching posts stay newest first. Clear restores the full list. Search text updates automatically when Jekyll builds the site; no extra metadata or indexing command is needed. Without JavaScript, all posts remain visible.

1. Copy a file in `blog-teaching/_posts/`, naming it `YYYY-MM-DD-short-title.md`.
2. Edit its metadata and write the body in Markdown:

   ```yaml
   ---
   title: Your post title
   short_title: A concise title for the Recent Posts list
   author: tina
   summary: A one-sentence description for links and page metadata.
   ---
   ```

3. Use an author key from `_data/authors.yml`, or add a new entry there with `name` and an optional `role`. The same record supplies the byline and feed attribution. The author keys are `tina` and `shiro`.
4. Preview the landing page and the individual post. Each title or "Read more" link opens the full post. The sidebar post list and previous/next links update automatically. Posts stay hidden until a build on or after the date in their filename.

To add an image, save it in `blog-teaching/images/` and reference it from the post with a description of the image and an optional italic caption on the next line:

```markdown
![What the image shows](/blog-teaching/images/my-image.png)
*Caption shown under the image.*
```

Images shrink to fit the column automatically.

To show several images as a carousel with previous/next arrows, list them in the post's metadata under a gallery name, then place the carousel where it should appear:

```yaml
galleries:
  my_gallery:
    - src: /blog-teaching/images/first.png
      alt: What the first image shows
      caption: Optional caption for this image
    - src: /blog-teaching/images/second.png
      alt: What the second image shows
```

```liquid
{% include blog-teaching-carousel.html images=page.galleries.my_gallery label="What the images show" caption="Optional caption for the whole set." %}
```

Readers can also swipe or use the arrow keys. Use underscores, not hyphens, in gallery names.

To end a preview earlier, put `<!--more-->` on its own line, with a blank line before and after it. The landing page shows the content before that marker, capped at 100 words, followed by "Read more". Without that marker, posts longer than 100 words use a plain-text preview of the first 100 words. Change `teaching_blog.preview_words` in `_config.yml` to adjust the limit.

The default layout and URL pattern are set in `_config.yml`. These posts use `/blog-teaching/short-title/` addresses. Choose distinct filenames after the date so each post has a unique address.

## Cite posts

Every teaching blog post automatically ends with a suggested citation. The shared post layout inserts `_includes/blog-teaching-footer.html`; no footer text is needed in individual Markdown files. This applies to existing and future posts.

The citation uses the author's full name from `_data/authors.yml`, the full post title as plain text, the blog title from `blog-teaching/index.html`, and the date shown in the byline:

```text
Author, Post title, Blog title, Month Day, Year. URL
```

The citation uses `teaching_blog.public_url`, so even a local preview supplies the public website address.

The "Share on X" button and custom social link previews are deferred in [this plan](docs/plans/blog-social-previews.md).
