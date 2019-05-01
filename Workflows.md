- TOC
{:toc}

## Working with Themes

### Gem-based theme selection

1. Select from the [list of supported themes](https://pages.github.com/themes/).
  1. Preview the theme at https://pages-themes.github.io/{repo-name}.
  1. Read the repo `README.md` for the name to use in `_config.yml`.
1. Edit `_config.yml`.
  1. Set `theme:` to the name of the gem from [step 1.2](step1-2) (usually `jekyll-theme-{repo-name}`).

*(Remember -- Changes to `_config.yml` aren't picked up by `jekyll serve` in watch mode, so a restart is necessary to preview changes.)*

### GitHub-hosted theme selection

1. Read the theme repo's `README.md` for the name to use in `_config.yml`.
1. Edit `_config.yml`
  - Set `remote_theme:` to the name of the gem from step 1.

### Theme modification

It's possible to override files from the theme directory in any of the following subdirectories:
- `assets/`
- `_layouts/`
- `_includes`
- `_sass`

Steps:
1. Install the theme locally by adding it to the Gemfile.
1. Run `bundle install`
1. Run `ls $(bundle show ${THEME-NAME})` to locate the theme directory.
1. Copy files you want to modify to the same relative path in the project directory.
  - If modifying stylesheets, also copy the main stylesheet for the theme.
    - Alternatively, override the stylesheets with more specific selectors (e.g. using #id)
