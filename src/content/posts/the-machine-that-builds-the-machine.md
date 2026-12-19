---
title: "The machine that builds the machine: how I made agent work simple, persistent, and reviewable"
date: 2026-12-18
excerpt: "ICM makes agent work readable. A small Rails app keeps the runs, logs and approvals."
source: linkedin
linkedin_url: https://www.linkedin.com/pulse/machine-builds-how-i-made-agent-work-simple-amir-baruch-yh1ye/
---

I wanted AI agents to do real work, but the hard part was not the model. The hard part was making the work clear, repeatable, and durable. A good demo is easy to admire and hard to trust the next day.

This is the system I built to fix that. It has two parts: ICM as the foundation that makes agent work readable, and a small Rails app that gives that work persistence, logs, and a human checkpoint. Together they form a machine that can build the work.

## The foundation: ICM makes agents readable

The first breakthrough was ICM, short for Interpretable Context Methodology The idea is simple: an agent works better when its context is explicit and organized. Instead of hiding the process in prompts and chat history, ICM puts the workflow in plain files.

In this project, the icm/ workspace holds a router (icm/AGENTS.md and icm/CONTEXT.md), a flow contract, and eight stage contracts for the blog workflow. It also holds shared rules for voice, quality, and the run state. Each run gets its own workspace under icm/runs/&lt;run_id&gt;/ with a state.md file that records where the run is.

That file matters more than it looks. state.md is the only resume point. A fresh agent run reads it, sees the current stage, and continues from there. It does not depend on CLI history or a previous conversation.

This is what demystified agents for me. The work is no longer "the agent did something." The work is a folder you can open. You can see the contract, the current stage, the notes, and the artifact. If you are curious about agents but they feel vague, go look up ICM. It makes the whole idea much simpler and easier to use.

![Run detail showing the approved article version, execution attempts, and the execution log.](/images/the-machine-that-builds-the-machine/workflow.png)

## What files alone could not give me

ICM gave me a clear workflow, but a real system needs more than files. I was missing persistence and a database. I also needed a way to see what happened during a run, and a safe way for a person to approve the result.

An agent CLI execution is disposable. It can start, do work, and exit. That is fine, as long as the run itself survives. But without an app around it, I had no durable record of runs, no stored execution logs, and no clean approval step.

I did not want the agent to "decide" that its own draft was good enough. I wanted the work to pause at a human checkpoint, then continue from the same state after a real decision.

## The Rails app that completes the machine

So I built a small Rails full-stack app and connected it to ICM through the coding-agent CLI. Rails triggers the workflow, runs the agent CLI, and shows the execution logs live. The agent does the workflow work inside the ICM workspace. When it reaches the review point, it asks for human approval. After the human decides, Rails starts a fresh CLI execution and the same run resumes from state.md.

The app is deliberately small. It uses Rails 8.1, Ruby 4.0.10, PostgreSQL 16, Hotwire (Turbo and Stimulus), Solid Queue, and Solid Cable. It has one workflow, one approval gate, and no auth, no tenancy, and no users table. Rails does not call a model provider directly and does not use a provider gem. It calls the agent CLI.

The database keeps the records that files alone were not giving me. There are four tables: workflow runs, executions, execution logs, and approvals. The app enforces simple rules: one active execution per run, and approval requests and decisions are idempotent. An approval applies to one exact artifact version. Approving version 1 never approves version 2.

The important split is this: the agent is disposable, but the run is not. The workflow state lives in the run workspace on disk. The run records live in PostgreSQL. That combination makes the system durable without making the agent mysterious.

## A blueprint you can copy

This is the part I want other people to take. You do not need a giant agent platform to get value from agents. You need a clear workflow, a durable record, and a human checkpoint.

Use ICM to define the work. Put the rules, stages, and state in files people can read. Use a coding-agent CLI to execute that workflow. Then put a small app with a database in front of it, so runs, logs, and approvals survive restarts, failures, and handoffs.

That is what "the machine that builds the machine" means to me. The system is not just producing one output. It is a setup that can produce real outputs again and again through the same visible process. Even this blog post was built through that workflow: researched, drafted, reviewed, and sent for approval as versioned files in a run workspace.

## Start small, make it visible

My advice is practical. Go look up ICM first. It takes the mystery out of agents and gives you a structure normal people can follow.

Then build the next step yourself: a small Rails app, a database, a CLI bridge, and one approval gate. Keep it boring. Make every run visible. Let the agent do the work, but keep the state, the records, and the final decision in a system you can trust.

That is how I turned agents from a demo into a machine I can actually use.

![Workflow runs dashboard showing one running job and the completed run for this article.](/images/the-machine-that-builds-the-machine/cover.png)
