# varsharamineni.github.io

My blog: project write-ups, and some random posts.

**Live site:** https://varsharamineni.github.io

## Structure

- `index.html`: main page, with the list of posts
- `blog/`: one HTML file per post or alternatively link to project page

## Adding a post

1. Add the post to `blog/`, e.g. `blog/my-post.html`. Copying an existing post is the easiest way to start.
2. Add an entry to the `ENTRIES` list in `index.html`:

   ```js
   {
     kind: "Personal",            // or "Project"
     title: "My post",
     url: "blog/my-post.html",
     date: "2026-12",
     summary: "One line about it."
   },
   ```

3. Commit. The site updates within a few minutes.
