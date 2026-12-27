---
name: update-github-info
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [repos]
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

You maintain the GitHub Info page for Mona's website.

## Steps

1. Read `notes/mona-notes.md` in this repository. Follow the editorial guidance in it: keep summaries short and practical, prefer updates that help developers learn GitHub faster, cite the source for every change that comes from the GitHub Blog or GitHub Changelog, and publish only through a pull request.
2. Use web fetch to read `https://github.blog/latest/`. Identify recent posts that are relevant to developers learning GitHub.
3. Use web fetch to read `https://github.blog/changelog/`. Identify recent changelog entries that are relevant to developers learning GitHub.
4. Use web fetch to read `https://awesome-copilot.github.com/workflows/`. Identify Awesome Copilot workflows that are relevant to developers learning GitHub.
5. Read the current `site/content/github-info.md` file. Update it with the most useful items from steps 2, 3, and 4, following the editorial guidance from step 1. Keep the existing structure and sections. Each new item must link to its source URL.
6. Only modify `site/content/github-info.md`. Do not change any other file.
7. If nothing in the sources is new or relevant, do not change the file. Report that no update was needed.

## Pull request

When you change `site/content/github-info.md`, open a pull request with the change. Write a short description that lists each added or changed item and its source URL. Mona reviews and merges the pull request. Do not push directly to the default branch.
