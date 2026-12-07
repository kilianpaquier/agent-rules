---
alwaysApply: false
applyTo: "**/*.md,**/*.md.*"
description: Markdown file conventions
globs: ["**/*.md", "**/*.md.*"]
paths: ["**/*.md", "**/*.md.*"]
trigger: glob
---

# Markdown

Follow the default [**markdownlint** rules](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md) alongside these rules, which override them.

## Human docs

Run devkit's `doc` skill when it is available, before every edit of a README, a CONTRIBUTING or a docs page, a one-word or grammar fix included.

- Write paragraphs of connected sentences for an intro and for reasoning.
- Put steps, requirements, limitations and technical facts (paths, limits, defaults, files) in lists, one sentence per item and one level deep.
- Use a table for a lookup across two dimensions (option and platform, resource and condition), one per section at most, and give sibling sections the same form.
- State no fact in the user's voice that the user didn't give.
- Match the document's existing heading style and decoration.
- Start no build, render or server for a page edit, since a page is prose rather than code.

## Sentences

- Write a tool, product or brand name in **bold** on every mention in running text, list items and table cells, never in a heading or a code span.
- Link the first mention of an external tool to its site, with the link around the bold name.
- Leave unlinked a platform every developer uses (an operating system, **git** and its hosts, a shell, an editor, **Docker**).
- Write identifiers, flags, environment variables, config keys, paths and short commands in backticks, and a concept in plain words ("the config directory").
- Name a value by the product it stands for (**Visual Studio Code**, not `vscode`) and an option by what it does, leaving its key to the page listing the options.
- Bold a label over a block only, rather than on every bullet.

## Blocks and links

- Put a command the reader runs in a fenced block with its language when it spans lines or is a key step such as installation.
- Put output or file content shown as an example in a fenced block too.
- Link a page on the words of the sentence that name its subject, never on "deep dive", "here" or "see", and never in a sentence that only points to it.
- Link the section that holds the fact rather than the top of its page, and never a source file of the repository.
- Write links inline as `[text](url)`, and a URL that must stay visible as `<url>`.

## Layout

- Put each sentence you write or reword on its own line, and leave the lines you don't touch as they are.
- Make a wrap the prose rules call for a plain newline, with no period or capital added, and reword a long sentence before wrapping it:

  ```md
  The cache keeps each response for an hour and serves it while the upstream is down, and once an entry expires, the cache refreshes it in the background from the closest healthy replica, so a slow or unreachable upstream never blocks a request that a stale entry can still answer.
  ```

  The rewrite rewords the facts rather than only cutting them, into two sentences that each fit on one line and need no wrap:

  ```md
  The cache serves each response for up to an hour, even when the upstream is down.
  Once an entry expires, the cache refreshes it from the closest healthy replica and keeps answering with the old copy until the new one arrives.
  ```

- Keep a heading in sentence case as a noun phrase, with no link, no skipped level, and no empty or one-sentence section under it.
- Keep a table cell to one clause and a table header to a short noun phrase.
- Use `-` for unordered lists and `1.`, `2.`, `3.` for ordered ones.
- Align the `|` of a table vertically, padding cells and the separator row to the column width.

| Column A     | Column B       |
| ------------ | -------------- |
| short        | a longer value |
| longer value | another value  |
