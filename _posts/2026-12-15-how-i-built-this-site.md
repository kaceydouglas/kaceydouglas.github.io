---
title: "How I Built This Site"
date: 2026-12-15
description: "How I set up this portfolio with Jekyll, and how I fixed the errors I hit along the way."
tags: [jekyll, github-pages, ruby]
---
Welcome to my site! This is where I'll share my projects, writing, and reports. For a first post, it made sense to start with the site itself: what it runs on, what broke while I was setting it up, and how I fixed it.

## What it runs on

- **[Jekyll](https://jekyllrb.com/)** turns Markdown files into a finished website.
- **[Minima](https://github.com/jekyll/minima)** is the theme. I kept its layout and changed the colours.
- **GitHub Pages** is the host, with GitHub Actions set to rebuild the site each time I push a change.

I write each post in a plain text file, and Jekyll handles the layout, the menu and the list of posts on the homepage.

## What broke

I set this up on a Mac with Ruby 4, and some of the errors came from using such a new version.

### Missing libraries

One error was `cannot load such file -- csv`. Ruby 4 no longer includes some libraries that Jekyll expects, so I added them to my Gemfile:

```ruby
gem "csv"
gem "base64"
gem "bigdecimal"
gem "logger"
gem "ostruct"
```

### The `github-pages` gem

Another was `undefined method 'tainted?'`. The `github-pages` gem uses an older version of Jekyll that crashes on newer versions of Ruby. I switched to Jekyll 4 and chose GitHub Actions for the build, so GitHub uses the same version I do.

### A page with no styling

At one point, a page loaded as plain black text. A page needs a layout before the theme applies to it, and a leftover `_layouts` folder can override the theme's own files. Setting the layout and renaming the folder brought the styling back.

## Making it green

Minima keeps its colours in variables, so a new colour scheme only takes a few lines:

```scss
$brand-color:      #3f5e45;   // sage green
$text-color:       #111111;   // black
$background-color: #f5faf5;   // very light green

@import "minima";
```

The order matters. The colours have to come before the import, or the theme uses its defaults.

## If you're building one too

1. **Restart Jekyll after editing `_config.yml`.** Other files reload when you save them, but that one doesn't.
2. **Hard refresh before you debug your CSS.** On a Mac, that's Cmd + Shift + R. The browser may be showing you an old copy.
3. **Write down every error and its fix.** My notes from this setup became this post.

Next, I'll be adding projects and reports. Thanks for reading!
