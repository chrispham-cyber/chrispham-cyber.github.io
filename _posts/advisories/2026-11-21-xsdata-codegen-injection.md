---
layout: post
title:  "xsdata: the one escape helper the namespace never went through"
date:   2026-11-21 09:00:00 -0500
categories: Advisories GHSA
tags: xsdata code-injection cwe-94 code-generator incomplete-fix python
---

xsdata turns an XML schema into Python data classes. If any value from the schema is written into the generated Python without escaping, a crafted schema can break out of the string it is placed in and inject code. xsdata had already been fixed for one case like this. I found another value that the fix did not cover.

| | |
|---|---|
| Target | tefra / xsdata |
| Advisory | GHSA-vg6j-22r4-h39g |
| Severity | High, local (AV:L), my estimate 7.8 |
| Weakness | CWE-94 |
| Pattern | Incomplete fix of an earlier escape |

### Root cause

After the earlier fix, xsdata had a helper that escapes string values before they go into generated source. The target namespace of the schema was written into the generated module without going through that helper. So a namespace string containing the right characters closes the Python string literal it sits in and adds code after it.

### Threat model

The person running xsdata generates Python from a schema they did not write, which is the normal case for a schema that comes from a third party or over the network. The injected code runs when the generated module is imported. It is a local execution bug rather than a remote one, which is why I put it at 7.8 and not higher.

### How I found it

This is incomplete-fix hunting. When a project fixes one injection by adding an escape helper, the useful question is which other places write a schema value into source and did not get the helper. I read those paths and the target namespace was the one that still went in raw. It is a sibling of an earlier CVE in the same generator for the same class of bug.

### Disclosure

The project does not take private advisories through GitHub, so I emailed the maintainer with a proof of concept that ran on the released version. He confirmed it the same day, said he was opening an advisory with a CVE request and crediting me, and that the fix would ship in the next release. That is the outcome I want from disclosure: a maintainer who can reproduce it quickly because the report is concrete.
