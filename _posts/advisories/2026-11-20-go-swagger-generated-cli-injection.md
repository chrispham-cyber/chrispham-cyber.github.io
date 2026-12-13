---
layout: post
title:  "go-swagger: a parameter name that wrote its own Go code"
date:   2026-11-20 09:45:00 -0500
categories: Advisories GHSA
tags: go-swagger code-injection cwe-94 code-generator openapi golang
---

go-swagger generates Go code, including a command-line client, from an OpenAPI specification. The name of a parameter from the spec was written into a Go template without escaping, so a crafted parameter name could break out of the string it belonged in and add code to the generated client. This was my first public advisory.

| | |
|---|---|
| Target | go-swagger / go-swagger |
| Advisory | GHSA-jg65-7rr2-w5r2 |
| Severity | Moderate 6.1 |
| Weakness | CWE-94 |
| Affected | &le; 0.36.7 |

### Root cause

The generator does escape some fields before putting them into Go source, for example it escapes backticks in certain places. The CLI flag template used the parameter name without that same escaping. A name chosen to include the right character closes the Go string literal it is placed in, and whatever follows becomes code in the generated file.

### Threat model

You generate a client from an OpenAPI spec you did not write, then build it. If the spec is hostile, the injected Go runs when the generated client is built or used. It needs you to generate and build from an untrusted spec, which is why it is Moderate rather than higher. It is still a real step, because pulling a third-party API spec and generating a client from it is a normal thing to do.

### How I found it

Code generators are my main area. The method is to read every place a value from the spec is written into generated source and check each one for the escaping the project uses elsewhere. The parameter name in the CLI flag template was the field that went in without it.

### Disclosure

I emailed the maintainer with a proof of concept that ran on the released version, and the advisory was published a few days later. A second advisory was filed afterwards for the same issue and closed as a duplicate of mine, so it is one bug, not two. go-swagger is a large and widely used project, which is part of why I remember this one.
