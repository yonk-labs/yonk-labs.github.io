---
title: "Plexus: One Postgres That Runs, Remembers and Tunes an Agent"
date: 2026-10-29
draft: false
tags: ["postgres", "agents", "pg-synapse", "stele", "pg-raggraph", "chunkshop"]
summary: "Plexus wires five of my projects through a single Postgres: an agent runtime, evidence-backed memory, time-travel retrieval and a self-tuning harness. It handles refund tickets under a changing policy, rolls back a bad refund inside the transaction, and tunes itself from its own runs. It also failed its own test for most of the first day, and I kept the log."
---

I have a problem. I keep building small tools that each solve one thing, and then somebody asks whether they work together, and I say "should!" with the confidence of a man who has never tested it.

So I tested it. [Plexus](https://github.com/TheYonk/plexus) wires five of my projects through one Postgres: [pg-synapse](https://github.com/yonk-labs/pg-synapse) runs the agent, [stele](https://github.com/yonk-labs/stele) remembers with receipts, [pg-raggraph](https://github.com/yonk-labs/pg-raggraph) retrieves with time-travel, and [chunkshop](https://github.com/yonk-labs/chunkshop) feeds it. Google's [harness2](https://github.com/google-research/harness2) supplies the tuning idea, which I rebuilt inside the database. A plexus is a braided bundle of nerves, and that's about what the wiring looks like. There's a [live presentation and walkthrough](https://theyonk.github.io/plexus/), and a [project page](/projects/plexus/) with the pieces.

## The test

Support triage under a changing refund policy. An agent works eight tickets. Four are refund requests, and the right answer depends on which policy was live on the ticket's date: a 14-day window until June 30, 2026, then 30 days from July 1. The other four test one escalation rule, enterprise and urgent, nothing else.

Good test, because an agent that grabs the newest policy blows the May tickets.

## What it does

The policy lookup is the easy one to explain. pg-raggraph returns the version in force on a given date, so May 20 gets refund-v1 and July 20 gets refund-v2, and the agent writes down which one it used.

The veto is the fun one. An inline trigger agent checks every refund INSERT against the policy that applied. A 61-day-old charge under a 30-day window fails with the agent's reason as the Postgres error, and the row never exists. A 22-day one goes through.

![A robot clerk stamps REJECTED on a 61 DAYS refund slip that dissolves; Yonk nods approvingly over a coffee.](inline-1.jpg)

My first attempt at that gate failed. The 4B local model fetched the right policy and then botched the date comparison, and let the 61-day refund through. The fix wasn't a better prompt. I moved the arithmetic into the SQL the gate runs, so the model gets `days_since_charge` handed to it and states the comparison. A database is better at subtraction than a 4B model. Who knew.

Memory works the way I wish my own did. Each decision becomes a stele memory that cites a `stele://` evidence artifact. When a refund gets reversed later, the correction supersedes the original instead of overwriting it, and `as_of` shows what the agent believed in the instant between the two writes. Past runs get searchable too: chunkshop reads each execution, rendered with `synapse.trajectory()`, into vector tables in the same database, so you can search "refund policy version applied" and land on the runs where it happened.

## The tuner, and the day it lost

This is the part I care about. The tuner proposes edits to the agent's prompt, memory and tool hints, probes them in fresh databases, and composes the winners. Every adopted edit and every lesson row cites the execution it came from.

On October 19, with Qwen3 4B on Ollama, the agent passed one of five assertion conditions before tuning. It labelled every refund urgent, escalated the wrong tickets and wrote no audit rows. After a tuning run it passed three. Nothing passed all five, and the tuner said so instead of declaring victory (more than I can say for most of my benchmarks).

The edit that mattered was tiny. Pro-tier tickets kept getting escalated even though the rule sat in the agent's memory as a formula. The lesson the tuner wrote: when the agent contradicts a rule stated as a formula, add the explicit negative case naming the combination it got wrong. Every run with that sentence got it right. Every run without it got it wrong. The tuner also refused to take credit for rewriting the policy skill, because every candidate changed that skill and none isolated it. I'd hire that reflector.

Then I switched to Qwen3.6-35B-A3B on vLLM, and both untouched baseline runs passed. So some of the day's failures were the small model, not the harness. On the bigger model the tuner won on cost: one candidate handed the agent a single copyable write statement per table, with the casts done in SQL, which killed the type and count retries. It used about 140,000 tokens against about 215,000 for the first baseline run, roughly a third less. The repo's committed reference run reports 37 percent fewer tokens per ticket. With the adopted harness applied, the full eight-ticket scenario passed all five conditions for the first time.

## What this doesn't prove

One scenario. Eight tickets. One policy change. The 4B model fails the full assertion more often than not, and the repo says so. The numbers in the deck come from the larger model, the tuner needs the Claude CLI as its improver, and the narrated videos need an ElevenLabs key. This is a demo and a design argument, not a product, and anyone who tells you otherwise about their demo is selling something.

The argument is the part I'll defend. When the runtime, the memory, the retrieval and the audit trail share one database, the interesting questions turn into queries. Which policy did the agent apply on that ticket? What did it believe last Tuesday? Which run taught it this lesson? All three are a `SELECT`.

Clone the repo and run it: `make up`, `make ingest`, `make seed`, `make run`, `make veto`, `make memory`, `make tune`. You need Docker, `psql`, Python 3.12, `uv` and Ollama. If your numbers don't match mine, I want to hear about it.
