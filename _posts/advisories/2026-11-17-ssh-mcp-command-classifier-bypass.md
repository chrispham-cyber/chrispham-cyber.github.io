---
layout: post
title:  "ssh-mcp: a destructive command the classifier read as safe"
date:   2026-11-17 11:00:00 -0500
categories: Advisories GHSA
tags: ssh-mcp command-injection cwe-78 classifier-bypass mcp variant-hunting
---

ssh-mcp decides whether a command is safe or destructive before it runs it. I found a way to make a destructive command read as safe, by passing it as the filter argument of `split`.

| | |
|---|---|
| Target | tufantunc / ssh-mcp |
| Advisory | GHSA-gpfp-xjq7-64hv |
| Severity | High |
| Weakness | CWE-78 |
| Pattern | New carrier for a known class |

### Root cause

The classifier tries to catch nested commands hidden inside flag values. Its heuristic only looks inside a flag value when that value contains whitespace, on the idea that a nested command needs a space somewhere. A value like `--filter=reboot` has no whitespace, so the classifier never inspects it and marks the whole command safe. But `split` runs its filter argument through a shell, so the command inside the filter runs.

```bash
split --filter=reboot /etc/hostname
```

### How I found it

This project already had an advisory, GHSA-5m7x, for the same class with a different command. When a fix is written against one specific command, I look for other commands that reach the same dangerous behaviour by a slightly different route. The question here was: which flags run a shell but carry a value with no whitespace, so the heuristic skips them. `split --filter` was a fresh carrier for the same underlying problem.

### Impact

A command the tool is meant to forbid gets classified as safe and runs. The classifier is the control, so a bypass of it is the whole bug.

### Disclosure

Reported through GitHub private advisory with a proof of concept at the classifier level. The maintainer accepted it the next day.
