---
title: A model name is not a route
description: Why Breatic pins selected language model backends, and what that does and does not change for an image prompt.
date: 2026-12-09
category: Engineering
author: Breatic team
draft: false
---

You rerun an image brief with the same description and camera settings. The pictures can still differ. That is part of working with generative models. But the image model is not the only step that can introduce differences. For Nano Banana 2, a language model can rewrite the brief before the image request goes out.

Breatic v0.0.45 makes two choices at that earlier step explicit. Selected language model routes name their serving backend, and Nano Banana 2's rewrite uses DeepSeek V4.1 Flash in place of DeepSeek V3. [See the v0.0.45 release notes](https://breatic.ai/changelog/v0.0.45/).

## Name the backend separately

A model ID says which model you asked for. It does not necessarily say which backend will serve it. If a route can silently fall back to another backend, a change in the result is harder to trace. Was it the prompt, a different backend, or ordinary variation?

The release configuration records the backend separately for selected language models and disables backend fallback on those routes. The constraint is deliberate. It removes one variable when investigating a change, but it does not promise identical answers or uninterrupted availability. Requests made with your own API keys still go to your providers. [Read the released routing configuration](https://github.com/orime-org/breatic/blob/v0.0.45/config/provider/llm.yaml).

## Treat prompt rewriting as its own step

The Nano Banana 2 rewrite takes the description and any camera information and asks for a structured prompt with subject, style, technical, lighting, and composition fields. The worker checks that the response can be parsed as JSON. If the rewrite does not produce usable JSON, it uses the catalog's fallback prompt. That is a fallback for the input text, separate from whether a language model request may change serving backends. [Read the released prompt-rewrite handler](https://github.com/orime-org/breatic/blob/v0.0.45/packages/worker/src/handlers/prompt-rewrite.ts).

When an image surprises you, it helps to know which step changed. The generation can still vary from one run to the next. What this release makes clearer is which language model rewrites the brief and which routes are allowed to serve it.
