# Contributing

## Cloud editing

Netlify CMS (TODO)

## Local Editing

You need to install the following:

- VSCode
- Git
- Git LFS
- PowerShell
- A package manager
  - Chocolatey on Windows
  - Snap on Linux
  - Homebrew on macOS

## Service incidents

Add one Markdown file per incident in [content/service-status](./content/service-status).
Use YAML front matter like this, followed by the incident description and updates:

```yaml
---
title: Recording uploads are unavailable
date: 2026-12-18T13:00:00+10:00
draft: true
affected_services:
  - Ecosounds
status: Investigating
next_update: Unknown
resolution_date: 2026-12-21 17:00+10:00
---
```

Hugo requires an explicit incident start `date`, a non-empty `affected_services`
list, `status`, `next_update` (a date or `Unknown`), and an estimated
`resolution_date` (text describing a date or range).

Use `YYYY-MM-DD` for dates in the incident text and `YYYY-MM-DD HH:mm+10:00`
for timestamps, using the appropriate UTC offset. In `date` and `next_update`,
use `2026-12-18T13:00:00+10:00` format so Hugo can parse the timestamp.
The site displays a space instead of `T`.

Place `<!--more-->` after the summary to control how much of the incident appears
on the status index. The **See more** link opens the full incident.

Set `draft: false` to publish. Set `status: Resolved` to move the incident into
the previous incidents list. The homepage warning disappears when there are no
published, unresolved incidents.
