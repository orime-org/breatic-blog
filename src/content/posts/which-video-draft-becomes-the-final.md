---
title: Which video draft becomes the final?
description: Two takes can share a prompt, a canvas node and even a task ID. How does Breatic send the one you picked to Seedance 2.5?
date: 2026-12-16T17:15:00+08:00
category: Engineering
author: Breatic team
draft: false
---

A cyclist rides past a shop window. In the first take, her reflection slips out of frame. In the second, it stays beside her until the camera turns the corner. The director wants the second take in 1080p.

Both clips came from one prompt. They share a canvas node. They even came back from the same generation task. So what can the editor send to the server that means *the second one*?

In [Breatic v0.0.50](https://breatic.ai/changelog/v0.0.50/), you can make a 480p draft with Seedance 2.5, review the motion, then request a 1080p or 4K final from that draft on the same node. Here’s what happens between picking a take and starting the final.

## One task, two takes

The editor keeps two pieces of information together. The task ID identifies the run. The result index identifies a take within that run. The first result has index zero, so the second take in our example has index one.

For the cyclist’s second take, the editor sends these parameters. The task ID below is an example.

```json
{
  "draft_of": {
    "taskId": "1b90e306-f56e-42e2-864e-86f50a4c5b75",
    "resultIndex": 1
  },
  "resolution": "1080p"
}
```

That pair also matters when two editors share a canvas. Imagine you open the generation panel while take one is showing. A teammate switches the node to take two while the panel stays open. When you press the button, the [panel reads the node again](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/web/src/spaces/canvas/generate/DraftFinalStrip.tsx#L79-L95). If the switch has reached your canvas, the request names take two.

## What the server can check

A task ID and a position give the server somewhere to look. The server checks that you can edit the draft’s project, that the run finished and that the chosen result has a reference it can use. The [release sets a 14-day window](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/config/node-tasks.yaml#L46) from completion. Opening the panel again won’t restart that clock.

For a run with multiple results, each result has its own saved reference. For a single result, the task itself can hold the reference. That shortcut works only for index zero. If someone asks for a second take that doesn’t exist, [the lookup returns no reference](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/domain/src/task/seedance-draft.ts#L106-L113). Quietly returning take one would produce a perfectly plausible video of the wrong shot.

## What the final should cost

Suppose the draft runs for six seconds. You’ve since set up a ten-second shot for your next idea. Which duration belongs in the estimate for the final?

Six seconds. The [server rebuilds the estimate](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/domain/src/task/seedance-draft.ts#L139-L165) from the saved draft, including its aspect ratio when specified and the length of any reference video it used. You choose the final resolution. The [worker retrieves the selected take’s reference](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/worker/src/handlers/model-task.ts#L205-L218) when it runs the job.

For the editor, there’s one useful habit here. Before ordering the final on a shared canvas, play the take that’s showing on the node. Watch the reflection all the way around the corner.
