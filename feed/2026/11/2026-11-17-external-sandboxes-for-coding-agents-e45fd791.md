---
id: feed-item/2026-11-17-external-sandboxes-for-coding-agents-e45fd791
type: feed-item
slug: 2026-11-17-external-sandboxes-for-coding-agents-e45fd791
schema_version: 3.0
title: External sandboxes for coding agents
kind: news
url: https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents
source: Simon Willison
source_tool: rss
published_at: '2026-11-17T22:52:29+00:00'
relevance: 7
credit: Public feed; link back to the original post and credit Simon Willison.
fields:
  categories:
  - sandboxing
  - security
  - ai
  - webassembly
  - generative-ai
  - llms
  - coding-agents
  - claude-code
  - codex
  - pi
provenance:
  generated_by:
    job: news-digest
    run_id: 4
  review:
    score: 10.0
  quotes:
    summary:
    - My post on the Prime Radiant blog introduces the external sandbox pattern, where code executed by the agent runs inside a dedicated sandbox while the agent itself lives outside of that sandbox.
tags:
- agents
- tooling
- safety
updated: '2026-11-19'
sources:
- url: https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents
  title: External sandboxes for coding agents
---

## Summary

The post introduces the external sandbox pattern for coding agents, where code executed by the agent runs in a dedicated sandbox while the agent remains outside. Three sandbox server implementations have been released using v86, Apple Containers, and Quicksand. These sandboxes include an optional HTTP/HTTPS allow-list proxy and credential replacement mechanism.

## Why It Matters

unknown
