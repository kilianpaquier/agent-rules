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

Run the `devkit:doc` skill when it is available, before every edit of a README, a CONTRIBUTING or a docs page, a one-word or grammar fix included.

- Write for the reader's job: what they get and what they do, leaving out internals they never touch.
- Write paragraphs of connected sentences for reasoning and for what a thing does.
- Keep lists for steps, requirements, limitations and other parallel items, one sentence per item and one level deep.
- Treat an edit as an edit of the whole document: reread around it, rewrite what you add or move to drop what the page already says, and leave the paragraphs around it as they are.
- State no fact in the user's voice that the user didn't give.
- Match the document's existing heading style and decoration.

## Sentences

- Write a tool, product or brand name in **bold** on every mention in running text, list items and table cells, never in a heading or a code span.
- Link the first mention of an external tool to its site, with the link around the bold name.
- Leave unlinked a platform every developer uses (an operating system, **git** and its hosts, a shell, an editor, **Docker**).
- Write identifiers, flags, environment variables, config keys, paths and short commands in backticks, and a concept in plain words ("the config directory").
- Bold a label over a block only, rather than on every bullet.
- Replace these phrases in the paragraphs you touch:

  | Instead of                        | Write                                 |
  | --------------------------------- | ------------------------------------- |
  | "In case it's needed to ..."      | "To ...", or "When you need to ..."   |
  | "one may provide"                 | "provide", or "you can provide"       |
  | "How to ?" (space before the "?") | "How to" or a heading naming the task |
  | "It's possible to ..."            | the action itself                     |
  | "It's worth noting ..."           | the fact itself                       |
  | "please note", "at this time"     | nothing                               |
  | "Additionally", "Moreover"        | the word that names the relation      |
  | "basically", "really"             | nothing                               |

## Blocks and links

- Put a command the reader runs in a fenced block with its language when it spans lines or is a key step such as installation.
- Put output or file content shown as an example in a fenced block too.
- Link a page on the words of the sentence that name its subject, never on "deep dive", "here" or "see", and never in a sentence that only points to it.
- Write links inline as `[text](url)`, and a URL that must stay visible as `<url>`.

## Layout

- Put each sentence you write or reword on its own line, and leave the lines you don't touch as they are.
- Wrap a long sentence with a newline before a transition word (`and`, `or`, `but`, `so`), adding no period or capital at the wrap, and reword it when the rules need it:

  ```md
  The cache keeps each response for an hour and serves it while the upstream is down, and once an entry expires, the cache refreshes it in the background from the closest healthy replica, so a slow or unreachable upstream never blocks a request that a stale entry can still answer.
  ```

  The rewrite rewords the facts rather than only cutting them, into two sentences that each need one link, and wraps the long one before `so`:

  ```md
  The cache serves each response for up to an hour, even while the upstream is down.
  An expired entry keeps answering requests while the cache refreshes it from the closest healthy replica,
  so a slow or unreachable upstream never makes a request wait.
  ```

- Keep a heading in sentence case, with no link and no skipped level, and a table cell to one clause.
- Use `-` for unordered lists and `1.`, `2.`, `3.` for ordered ones.
- Align the `|` of a table vertically, padding cells and the separator row to the column width.

| Column A     | Column B       |
| ------------ | -------------- |
| short        | a longer value |
| longer value | another value  |
