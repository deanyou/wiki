---
layout: default
title: How to Add an Article
parent: English
nav_order: 4
---

# How to Add an Article

> 中文版：[如何新增一篇文章](../contributing.md)

1. Fork this repository. Skip this step if you write in the main repository directly.
2. Create a `.md` file in the folder of the matching section. If the section does not exist, create the folder and the section page first.
3. Add front matter at the top of the file. The front matter states the title and the section:

   ```yaml
   ---
   layout: default
   title: Article Title
   parent: Section Name
   nav_order: 1
   ---
   ```

4. Put images and other assets in a folder that carries the name of the article. Example: the article is `/en/eda/rule2drc.md`, so an asset goes to `/en/eda/rule2drc/diagram.png`.
5. Add a link to the new article in the article list of the section page.
6. Open a pull request and describe the change in one short sentence.

## Bilingual Convention

This site is bilingual. Follow these rules for every new article:

- Chinese pages live at the repository root. The English version mirrors the same path under `en/`. Example: the Chinese page is `eda/virtuoso-cli.md`; the English version is `en/eda/virtuoso-cli.md`.
- Add one line at the top of each page that links to the other language version. Copy the format from an existing article.
- Write English in the ASD-STE100 style: short sentences, active voice, one term for one meaning. Do not paraphrase freely; the English text matches the Chinese text.
- Write each new article in both languages. Update the article lists on the section pages and the resources pages on both sides.

## UI Convention

Before you build UI for this site, read the taste canvas in `taste/wiki/index.html`. The canvas holds values that extract-taste measured from this site. Use its `:root` values, the rules in its header, and the components it rebuilds. Do not start a new palette or a new type scale.

## Technical Details

- Authors write content in Markdown. Jekyll renders the site. The theme is just-the-docs. GitHub Pages hosts the site.
- Local preview: install Ruby, then run `bundle install` and `bundle exec jekyll serve` in the repository root.
- Every page shows an "Edit this page on GitHub" link at the bottom. Small fixes can go through that link directly.
