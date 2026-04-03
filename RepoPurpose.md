# RepoPurpose — AI Dev Tasks

## What This Repo Is About

This repository is a **prompt engineering toolkit** for AI-assisted software development inside VS Code. It provides a set of reusable `.prompt.md` files that impose a structured, repeatable workflow on top of VS Code's AI Agent capabilities — turning freeform AI chat into a disciplined feature-building pipeline.

## The Problem It Solves

Developers using AI coding assistants often throw large, vague requests at the model and get unpredictable results. Complex features get lost in translation, context drifts, and there's no clear checkpoint to catch mistakes before they compound.

**AI Dev Tasks** addresses this by breaking AI-assisted development into three discrete, human-gated phases:

1. **Scope** — Generate a Product Requirements Document (PRD) through guided Q&A.
2. **Plan** — Decompose the PRD into a hierarchical, numbered task list with sub-tasks.
3. **Execute** — Walk the AI through the task list one sub-task at a time, requiring human approval before advancing.

## How It Works

The repo ships three prompt files, each driving one phase of the workflow:

| File | Phase | Purpose |
|------|-------|---------|
| `create-prd.prompt.md` | Scope | Guides the AI to ask clarifying questions and produce a structured PRD |
| `generate-tasks.prompt.md` | Plan | Reads a PRD and generates a numbered parent/sub-task breakdown |
| `process-task-list.prompt.md` | Execute | Instructs the AI to implement one sub-task at a time, mark completion, and wait for user go-ahead |

## Who It's For

- Developers who use VS Code's AI Agent (e.g., GitHub Copilot Chat) and want more control over multi-step feature builds.
- Teams that want a lightweight, file-based process for AI-driven development without adopting a full project management tool.
- Anyone experimenting with prompt-chaining techniques to get higher-quality output from large language models.

## Key Design Principles

- **Human-in-the-loop**: Every phase ends with a checkpoint where the developer reviews and approves before the AI moves on.
- **Junior-developer clarity**: PRDs and task lists are written to be understandable by a junior developer — explicit, unambiguous, and jargon-free.
- **Incremental progress**: Work is done in small, verifiable increments rather than one large generation pass.
- **Portable and lightweight**: No dependencies, no build tools — just Markdown files you drop into any project.

## In Summary

**AI Dev Tasks** turns your AI coding assistant from a one-shot code generator into a methodical collaborator that scopes, plans, and executes features under your supervision — one step at a time.
