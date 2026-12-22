# blog

A GitHub Pages site. A merge to `main` publishes it.

## Add a post

Add one file by pull request to `main`:

```
_posts/YYYY-MM-DD-short-title.md
```

The file name holds the date and a short title, in lowercase with dashes. The
file starts with this header, then the text in markdown:

```
---
layout: post
title: "The title of the post"
date: YYYY-MM-DD
---

The first paragraph.
```

- Use the same date in the file name and in the header.
- A post dated after today (UTC) does not show.
- The home page lists the posts, newest first. Do not edit it for a new post.

## Check and publish

The `build` check builds the site on each pull request. It must pass before
the merge. After the merge, GitHub Pages builds and publishes `main`.

This repository is public. Put nothing private in a file, a commit message or
a pull request.
