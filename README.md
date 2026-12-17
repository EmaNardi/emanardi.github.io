# Projects

A minimal GitHub Pages blog. The homepage only lists published posts.
There are no sample or placeholder posts.

## Publish the site once

1. Create a new **public** GitHub repository called **emanardi.github.io**.
2. Upload the contents of this folder to the root of the repository's main
   branch, keeping the `_layouts` folder. If GitHub skips the empty
   `_posts` folder, you can create it with your first post.
3. Go to **Settings → Pages**. Select **Deploy from a branch**, then
   **main** and **/(root)**. Click **Save**.
4. Once the first deployment finishes, open <https://emanardi.github.io/>.

You can also use a differently named repository. The same files work
from a project URL under your GitHub Pages site.

## Add a post

On GitHub, click **Add file → Create new file**. Set the filename to
`_posts/YYYY-MM-DD-your-post.md`, using today's date (or a past date).
Paste this at the top, then write the post below it:

```markdown
---
title: "My first project"
---

Write your post here in Markdown.
```

Commit it to the publishing branch. GitHub Pages builds a separate page
for the post and adds a link to the homepage, newest first. To edit or
remove a post, edit or remove that Markdown file and commit the change.
Anything you publish here is public.
