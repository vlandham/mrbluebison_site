# mrbluebison.com

## Publishing

Push to `main` to publish. The workflow in `.github/workflows/pages.yml` builds
the site with GitHub's official Jekyll action and deploys it to GitHub Pages.
Pull requests get built too, but not deployed. To redeploy without a new commit,
run **Deploy site to GitHub Pages** from the **Actions** tab.

Keep the custom domain set to `mrbluebison.com` in **Settings > Pages**.
Actions publishing uses that setting, not the repository's `CNAME` file.

The workflow uses the GitHub Pages Jekyll environment for hosted builds.

## Local preview

Run `make up`. It uses mise's Ruby 3.3, installs gems if needed, and starts
Jekyll with live reload, opening the site in your browser.

Or, by hand with Ruby and Bundler:

```sh
bundle install
bundle exec jekyll serve
```

Open the local URL printed by Jekyll (usually `http://127.0.0.1:4000`). The
`github-pages` dependency in `Gemfile` provides Jekyll and the supported
plugins. Pull requests also run the hosted Pages build.