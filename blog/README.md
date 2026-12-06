# Blog

Each post is a directory, `blog/posts/<slug>/`, that holds `post.md` and its images.
`blog/posts.json` lists the published posts. Each entry needs `slug`, `title`, and `date` (`YYYY-MM-DD`); `description` is optional.
The homepage shows the three newest posts, and `blog/` shows all of them.
When the list is empty, the homepage hides the blog section and its navigation link.

## Archive

`blog/_archive/` holds unfinished and retired posts.
GitHub Pages does not publish directories whose names start with an underscore, so archived posts are not on the site.
They are still readable in this public repository.

To archive a post, move its directory from `blog/posts/` to `blog/_archive/` and its entry from `blog/posts.json` to `blog/_archive/posts.json`.
To publish an archived post, move both back. For example, to move the directory:

```sh
mkdir -p blog/posts
git mv blog/_archive/sculpting-code blog/posts/sculpting-code
```

## Tests

Run `python3 -m http.server 8765` from the repository root and open `http://localhost:8765/tests/blog.html`.
