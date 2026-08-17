# X Intelligence Agent

An AI agent that turns X feeds into **personalized intelligence**.

Instead of simply summarizing what someone posted, the agent is designed to answer:

> **What happened, what matters, and why should I care?**

## Problem

Following people on X is increasingly difficult. Valuable information is buried among:

* Noise and repetition
* Conversations and replies
* Unrelated posts
* High-volume accounts
* Information that is interesting but irrelevant to you

Traditional feed readers optimize for chronology or engagement.

This project explores a different approach: **personal relevance**.

## Vision

Give the user an information agent that understands:

1. **Who and what they follow**
2. **What they care about**
3. **What they already know**
4. **What has changed**
5. **Why the change matters**

## Initial Product

The first version focuses on a narrow workflow:

**User → X account/topic → personalized intelligence**

The agent will:

1. Retrieve relevant posts
2. Filter noise
3. Group related information
4. Identify meaningful developments
5. Summarize them in context
6. Explain why they may matter to the user

## Example

Instead of:

> "Person X posted 12 times today."

The goal is:

> **Three things changed today**
>
> **1. New development**
> What happened...
>
> **Why it matters**
> This is relevant because...
>
> **2. Emerging theme**
> Several posts indicate...
>
> **Worth reading**
> → Original posts

## Development Philosophy

This project follows a simple principle:

> **Build the workflow before building the platform.**

The initial goal is not to create another generic AI wrapper or dashboard.

It is to build one useful workflow exceptionally well and learn from real usage.

## Roadmap

* [ ] Single-account intelligence
* [ ] User-defined interests
* [ ] Relevance filtering
* [ ] Thematic clustering
* [ ] Personalized summaries
* [ ] Historical context
* [ ] Multiple-account intelligence
* [ ] Topic-based intelligence
* [ ] Persistent user preferences
* [ ] Evaluation of relevance and accuracy

## Technology

The architecture is intentionally modular so that models, retrieval systems, and external APIs can evolve independently.

The project may integrate with the X API and other services as development progresses.

## Status

**Early-stage / experimental**

This repository is being developed as a real product experiment. APIs, architecture, and functionality are expected to change.

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

See [`LICENSE`](LICENSE) for the full license text.
