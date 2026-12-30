# feiesos.github.io

Feiesos' blog, built with [Hugo](https://gohugo.io/) and deployed to
GitHub Pages by GitHub Actions on every push to `main`.

The theme ([nostyleplease](https://github.com/hanwenguo/hugo-theme-nostyleplease))
is a git submodule; local customizations live in `layouts/` and `assets/`
as overrides, not inside the theme.

## Local development

```sh
git clone --recurse-submodules https://github.com/feiesos/feiesos.github.io.git
cd feiesos.github.io
hugo server
```

Build output (`public/`) and Hugo caches are generated, not committed.
