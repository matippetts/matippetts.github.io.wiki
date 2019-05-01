Based on [this Gist](https://gist.github.com/suewonjp/7493de784f4a88c63d1810031609ee35), [this guide](https://help.github.com/en/articles/adding-or-editing-wiki-pages), and [the gollum wiki](https://github.com/gollum/gollum/wiki)

## Installing & running gollum

The Wiki engine used by GitHub is [gollum](https://github.com/gollum/gollum).

Install:  
`sudo gem install gollum`

Run:  
`cd ${wiki-repo}; gollum`

View: [http://localhost:4567](http://localhost:4567)

## Clone the wiki repo

`git clone https://github.com/{account}{repository}.wiki.git`

## Authoring content

Note: **Changes must be committed to Git before they will show up in the preview website.** Also, you can create multiple branches in the usual way. However, **only the `master` branch is visible to the wiki website.** So using feature development branches doesn't really work without merging to `master` first and being prepared to issue lots of `git revert HEAD` commands.

### Links

- "wikilink" piped link markup, according to [MediaWiki](https://www.mediawiki.org/wiki/Help:Links):  
  `[[File Title|displayed label]]` **DOES NOT WORK:** [[Home|go home]]
- "wikilink" piped link markup, according to [GitHub](https://help.github.com/en/articles/editing-wiki-content#adding-links):  
  `[[Link Text|name-of-wiki-page]]` **WORKS:** [[go home|Home]]

A complete reference on GitHub wikilink-style tags is available in the [gollum wiki](https://github.com/gollum/gollum/wiki#tags).

### Regular files

- The page title is derived from the filename, _sans_ filetype extension.
- File-naming:
  - follows the kebab-case convention
  - respects capitalization
  
### Special files

- `_Sidebar.md`
- `_Header.md`
- `_Footer.md`

### Diagrams

#### PlantUML

When running gollum locally, enabling PlantUML works by passing the URL of the server as a command-line option:

```bash
gollum --plantuml-url "https://www.plantuml.com/plantuml/png"
```
  
[Using a config.rb file](https://github.com/gollum/gollum/wiki/Custom-PlantUML-Server#configuring-a-plantuml-server) does not seem to work, either with SSL (https) or without (http).

Wonderfully however, it seems to work just fine in production (on GitHub). Create a `config.rb` file with the following contents:

```ruby
wiki_options = {
  :plantuml_url => "https://www.plantuml.com/plantuml/png"
}
```

Note: Replace `png` with `svg` or `txt` (ascii) to change the output format.

Source:

```
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml
```

Result:

@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml

#### [WebSequenceDiagrams](https://www.websequencediagrams.com/)

[Syntax help](https://www.websequencediagrams.com/examples.html)

Source:

```
{{{{{{ blue-modern
    alice->bob: Test
    bob->alice: Test response
}}}}}}
```

Result:

{{{{{{ blue-modern
    alice->bob: Test
    bob->alice: Test response
}}}}}}


### [Supported markup](https://github.com/github/markup#markups) languages

-   [.markdown, .mdown, .mkdn, .md](http://daringfireball.net/projects/markdown/) -- `gem install commonmarker` (<https://github.com/gjtorikian/commonmarker>)
-   [.textile](https://www.promptworks.com/textile) -- `gem install RedCloth` (<https://github.com/jgarber/redcloth>)
-   [.rdoc](https://ruby.github.io/rdoc/) -- `gem install rdoc -v 3.6.1`
-   [.org](http://orgmode.org/) -- `gem install org-ruby` (<https://github.com/wallyqs/org-ruby>)
-   [.creole](http://wikicreole.org/) -- `gem install creole` (<https://github.com/larsch/creole>)
-   [.mediawiki, .wiki](http://www.mediawiki.org/wiki/Help:Formatting) -- `gem install wikicloth` (<https://github.com/nricciar/wikicloth>)
-   [.rst](http://docutils.sourceforge.net/rst.html) -- `pip install docutils`
-   [.asciidoc, .adoc, .asc](http://asciidoc.org/) -- `gem install asciidoctor` ([http://asciidoctor.org](http://asciidoctor.org/))
-   [.pod](http://search.cpan.org/dist/perl/pod/perlpod.pod) -- `Pod::Simple::XHTML` comes with Perl >= 5.10. Lower versions should install Pod::Simple from CPAN.