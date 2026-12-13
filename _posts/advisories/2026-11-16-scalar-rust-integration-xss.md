---
layout: post
title:  "scalar: the same XSS, in the integration the fix did not reach"
date:   2026-11-16 15:00:00 -0500
categories: Advisories GHSA
tags: scalar xss cwe-79 incomplete-fix rust api-reference
---

scalar renders an API reference page. It builds that page by putting a configuration object into an inline script. If the configuration is not escaped for a script context, a value that closes the script tag can inject markup and run script. scalar had been fixed for this once already. The Rust integration built the same page its own way and did not get the fix.

| | |
|---|---|
| Target | scalar / scalar |
| Advisory | GHSA-7f7v-prxh-g9m9 |
| Severity | Moderate |
| Weakness | CWE-79 |
| Pattern | Incomplete fix across integrations |

### Root cause

The page carries its configuration in an inline `<script>` block. To be safe there, the characters that can end a script context have to be escaped before the configuration goes in. The earlier advisory, GHSA-x592, fixed this for the main integrations. The Rust crate assembled the inline-script page by its own path and still placed the configuration in without that escaping, so attacker-controlled configuration could break out of the script.

### How I found it

Incomplete-fix hunting across language integrations. A library like scalar has the same feature implemented several times, once per language it supports. When one integration is fixed, the others are worth reading, because the fix often lands in the main code path and not in every sibling. I read each integration that builds the inline-script page and the Rust one still concatenated the configuration without escaping.

### Impact

Script execution in the API reference page, driven by configuration an attacker can influence. It is the standard effect of cross-site scripting: running script in the context of the page a user is viewing.

### Disclosure

Reported through GitHub private advisory. It is published with my credit accepted.
