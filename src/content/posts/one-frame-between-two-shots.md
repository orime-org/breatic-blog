---
title: One frame between two shots
description: A coffee cup changes hands between takes. Put the two sides of the cut next to each other on the canvas to catch the jump.
date: 2026-12-25T19:44:00+08:00
category: Engineering
author: Breatic team
draft: false
---

A woman lifts a coffee cup with her left hand. Cut to a close-up. The cup is in her right hand.

Both clips looked fine when you watched them separately. To see what happened at the cut, you need two pictures side by side.

## Put the cut on the canvas

In [Breatic v0.0.57](https://breatic.ai/changelog/v0.0.57/), right-click the outgoing video and choose **Last frame**. Right-click the incoming video and choose **First frame**. Each action adds an image node connected to its source video. Move the two images next to each other.

Start with the cup. Which hand holds it? Is the rim already touching her lips? Which way does the handle point? A close-up can put the cup in a different part of the picture and still feel continuous. Swapping hands halfway through a sip is harder to explain.

Taking these frames costs no credits. You can check several takes before spending anything on another generation.

## Give the next shot a starting point

Suppose the wide shot ends with the cup just below her mouth, exactly where you want it. Keep that frame. On a new video node, choose a generation mode that accepts a first frame and pick the extracted image in the **First frame** field.

Try a direction that starts with the action already in progress.

> She finishes lifting the cup with her left hand, takes a sip and looks up at the door. The camera moves slowly closer.

This gives you a continuous move from the wide shot. For a hard cut to a close-up, keep the two stills as a continuity check instead. Starting from the wide image would also carry over its framing.

Play the cut once more. Two stills can tell you where the hand is. You need motion to tell whether it suddenly sped up or stopped.

## Why the last frame is number 74

The [canvas menu](https://github.com/orime-org/breatic/blob/ca573ca6fe0ce5a881a0cf795f02ba36af933f94/packages/web/src/spaces/canvas/NodeContextMenu.tsx#L474-L484) sends your choice straight to the [frame extraction tool](https://github.com/orime-org/breatic/blob/ca573ca6fe0ce5a881a0cf795f02ba36af933f94/packages/web/src/spaces/canvas/CanvasSpace.tsx#L4707-L4735). It uses the frame count of the video prepared for display.

Our [75-frame test clip](https://github.com/orime-org/breatic/blob/ca573ca6fe0ce5a881a0cf795f02ba36af933f94/packages/web/src/spaces/canvas/__tests__/CanvasSpace.first-last-frame.test.tsx#L79-L100) starts at index 0 and ends at index 74. The test takes both frames in quick succession and checks that each gets its own image node and a connection back to the video. That connection matters when you have six nearly identical cups on the canvas and need to find the take worth keeping.

The [credit policy for frame extraction](https://github.com/orime-org/breatic/blob/ca573ca6fe0ce5a881a0cf795f02ba36af933f94/packages/shared/src/mini-tools/platform-funded.ts#L1-L11) covers the stills. Generating another video is a separate action with its own estimate.
