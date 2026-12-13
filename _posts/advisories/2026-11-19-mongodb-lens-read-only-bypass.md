---
layout: post
title:  "mongodb-lens: read-only, except for the tool that could still write"
date:   2026-11-19 13:00:00 -0500
categories: Advisories GHSA
tags: mongodb-lens cwe-20 read-only-bypass security-control-bypass mcp mongodb
---

mongodb-lens has a read-only mode. It is meant to stop the tool from changing data, and it works by disabling the tools that can modify things. The aggregation tool was not on that disabled list, and an aggregation pipeline can write with an `$out` or `$merge` stage. So under a configuration that says no modifications, I could still create and overwrite a collection.

| | |
|---|---|
| Target | furey / mongodb-lens |
| Advisory | GHSA-5v9w-pf6p-4j65 |
| Severity | Moderate |
| Weakness | CWE-20 |

### Root cause

Read-only was enforced by a per-tool block list rather than by a rule about what each tool can do. The aggregation tool reads data in the normal case, so it was treated as safe and left off the list. But MongoDB aggregation ends in a write when the pipeline includes `$out` or `$merge`. The pipeline handling only sanitized `$text`, with no guard for the stages that write.

### How I found it

I compared the read-only block list against the full set of tools and asked which tool is not obviously a write but can still write. Aggregation with `$out` or `$merge` is exactly that kind of tool. There was a close precedent in another database tool, DBHub, which had the same shape of read-only bypass, so I knew the pattern was worth checking here.

### Proof

On the released version, under a read-only configuration, I ran an aggregation whose `$out` stage created a new collection and overwrote a target collection. As a counter-test I gave the tool a MongoDB user whose database role was itself read-only, and the database blocked the write. That counter-test is the point of the finding: the gap is in the application's claim of read-only, not in the database. If you relied on the app's read-only mode and gave it a write-capable database user, you did not have read-only.

### Severity

Moderate, with the precondition that the configured database user can write. I stated that precondition plainly, because it is what separates this from a worse rating.

### Disclosure

Reported through GitHub private advisory. It is published with my credit accepted.
