# jekyll-admin CMS for Jekyll

[jekyll-admin](https://jekyll.github.io/jekyll-admin/) is a Jekyll plugin that provides a Markdown-based CMS similar to the [[other options | Jekyll-content-authoring-options]]. It's not whitelisted by GitHub Pages, so unfortunately it doesn't work on live (production) sites. However, since [[Prose | Prose-markdown-editor]] has the opposite problem of **only** working on GitHub repositories, they complement each other nicely.

To enable jekyll-admin, add it to the `jekyll_plugins` group in your `Gemfile`.  
Since it doesn't work on GitHub Pages, don't bother adding it to the `plugins` list in your `_config.yml`.

To configure metadata form controls for different content types, add [front-matter defaults](https://jekyllrb.com/docs/configuration/front-matter-defaults/) to your `_config.yml`. You can still get a control to show up for fields without a sensible default by just setting the default value to an empty string or zero-member array.

So far, I'm not aware of any way to create select fields.
