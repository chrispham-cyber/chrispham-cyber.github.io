---
layout: post
title:  "mcp-shell-server: a safe PATH that was set, then not used"
date:   2026-11-16 12:00:00 -0500
categories: Advisories GHSA
tags: mcp-shell-server cwe-426 search-path mcp configuration
---

mcp-shell-server can be configured with a safe PATH, so the commands it spawns are looked up only in directories the operator trusts. I found that the configured safe PATH was not actually applied on the call that spawns the process, so the child inherited the server's own environment instead.

| | |
|---|---|
| Target | tumf / mcp-shell-server |
| Advisory | GHSA-x97g-5v53-g5cq |
| Severity | High 7.0 |
| Weakness | CWE-426 |

### Root cause

The safe child PATH was set up in configuration, but it was not passed into the actual process-creation call. Without it, the operating system resolves the command name using the PATH the server inherited. So a binary with the same name sitting earlier in that inherited PATH runs instead of the intended one, which is the exact outcome the safe PATH was meant to prevent.

### How I found it

I followed the configured safe-PATH value from where it is read to where a process is actually created, and the two did not meet. The configuration gave the impression of containment that the spawn did not carry out. Tracing a security value to its real use point, rather than trusting that it is used, is most of the work in a finding like this.

### Impact

Command resolution happens outside the intended safe directory. An attacker who can place or influence a same-named binary earlier in the inherited PATH gets it run in place of the real command.

### Disclosure

Reported through GitHub private advisory. The advisory is published with my credit accepted.
