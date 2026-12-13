---
layout: post
title:  "Flowfile: a code sandbox that read names, beaten with bytes"
date:   2026-11-21 14:00:00 -0500
categories: Advisories GHSA
tags: flowfile rce deserialization cwe-502 cwe-94 sandbox-escape pickle polars
---

Flowfile is a visual data tool. One of its nodes lets you write Polars code, and the server runs that code. To keep that safe, the server checks the code before running it, and blocks dangerous things like `__import__` or `getattr`. I found a way to run arbitrary Python anyway, as a normal non-admin member, by giving the server something it would not read as code at all.

| | |
|---|---|
| Target | Edwardvaneechoud / Flowfile |
| Advisory | GHSA-j7qm-5jvr-886f |
| Severity | High 8.8 |
| Weakness | CWE-502, CWE-94 |
| Version | v0.25.0 |

### Where the check is

The validator is `_validate_code` in `shared/polars_code_parser.py`. It parses the submitted code and walks the syntax tree, comparing names against a block list. The routes that reach it sit behind `get_current_active_user` and have no admin gate, so a member with `is_admin: false` can reach the node.

### Root cause

The validator reasons about names. It looks at identifier nodes in the parsed tree and rejects the ones on the block list. But a method call like `deserialize` or `b64decode` is an attribute access, not a bare name, so the block list never applies to it. That let me write a line the validator accepts, which then hands bytes to a deserializer:

```python
pl.LazyFrame.deserialize(BytesIO(base64.b64decode(BLOB)))
```

Every piece here is allowed. `BytesIO` is a permitted safe global, and a standard base64 string has no double underscore in it. The important part is the last step. Polars' own documentation for `LazyFrame.deserialize` warns that it can execute arbitrary code, because it unpickles a query plan that may carry a Python function. So the pickle runs a gadget at the moment of deserialize, before any data is even collected.

### How I found it

I was reading for the gap between what the validator understands and what actually runs. The validator thinks in terms of names and calls. Pickle thinks in terms of bytes and does not care what the names looked like. When a sandbox and a deserializer disagree about what the input is, the deserializer wins.

### Proof

I built this in a disposable Docker setup on the released version, with a canary string that the payload printed from inside the worker container, so I could show the exact effect. As a control I sent `getattr(__import__('os')...)` through the same node, and the validator rejected it. That control matters: it shows the sandbox was live and that the deserialize line genuinely went around it, rather than the sandbox being off. I reproduced the whole thing as a non-admin member, not just as an admin.

### Scope and severity

This applies to the Docker, multi-user deployment, where one member running code in a shared worker is a real boundary. The desktop single-user install is out of scope, and I said so in the report. I kept the rating at 8.8 with an unchanged scope rather than reaching for a higher scope-changed number, and I noted that root in the container was the shipped compose default, not something the bug itself grants.

### Disclosure

Reported through the project's GitHub private advisory. It went to triage with my credit accepted, rated High 8.8.
