---
title: Pricing the model a toggle actually calls
description: How Breatic keeps a video's estimate tied to the model selected by the Prime switch.
date: 2026-12-10
category: Engineering
author: Breatic team
draft: false
---

Take the same prompt, resolution, and length, and toggle Prime on a HappyWan video. Those inputs stay put, but the model that runs the job changes. In that case, reusing the old estimate would show the price of a request we aren't about to send.

That is the distinction behind the Prime switch in Breatic v0.0.47. It starts off. Turn it on and the picker still shows a variant of HappyWan, while the request goes to the Prime model. [See the v0.0.47 release notes](https://breatic.ai/changelog/v0.0.47/).

## Pick the model before building the request

For text-to-video through the Breatic gateway, the two model IDs are `happywan-text-to-video` and `happywan-prime-text-to-video`. The catalog says which switch chooses between them. The request builder uses that decision to choose the endpoint and leaves the local `prime` field out of the request body. The upstream gets the model ID it expects and the inputs it actually needs. The same pattern serves the other HappyWan video modes without giving the picker a separate Prime entry for every mode. [Read the released video bindings](https://github.com/orime-org/breatic/blob/v0.0.47/config/provider/media/video.yaml).

## No price is different from the base price

The gateway publishes pricing rules by model. Breatic associates each switch value with the rule for the model that value selects. If the gateway has published the regular rule but not the Prime rule, the Prime run has no estimate from that route. It does not quietly inherit the price of the regular model. [Read how gateway pricing is attached to the switch](https://github.com/orime-org/breatic/blob/v0.0.47/packages/provider/src/provider.ts).

The estimate is a calculation for the planned request. Actual cost is what the upstream reports for the run. Keeping those separate makes it possible to check whether the model selected in the panel is the same one whose cost reached settlement.
