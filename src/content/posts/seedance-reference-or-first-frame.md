---
title: Should the train be in the first frame?
description: A toy train, a tunnel, and two ways to start a shot with Seedance 2.6. Where you put the photo changes what the opening frame asks for.
date: 2026-12-20T12:50:00+08:00
category: Product Updates
author: Breatic team
draft: false
---

You want a five-second shot of a red toy train coming out of a tunnel. For the first two seconds the track should be empty. You have a beautiful close-up of the locomotive, right down to the little brass bell.

If you put that photo in the first-frame slot, you’ve already shown the train. The prompt asks for a surprise that the opening shot gives away.

[Seedance 2.6 and 2.6 Flash in Breatic](https://breatic.ai/changelog/v0.0.54/) give you two ways to use the same photo. Choose based on what the audience should see at zero seconds.

## Let the train arrive later

Choose **Text to Video** and add the close-up as an image reference. The name of this mode can be easy to miss when you already have a picture. You can still use that picture to describe the subject.

Try a five-second clip with this prompt.

> A locked camera looks down an empty model railway toward a dark tunnel. For two seconds, only the rails and the tunnel are visible. A bell rings. The red locomotive from the first reference image rolls out of the tunnel toward the camera. Keep its brass bell and black wheels in view.

The reference describes the train. The prompt gives it an entrance. If the timing matters to the edit, check the first frame where the red paint becomes visible and trim to the beat you need.

## Start on the bell instead

Keep the close-up and change the opening of the story. This time the audience sees the train immediately, but only discovers that it’s a toy when the camera pulls back.

Choose **Image to Video** and put the close-up in the first-frame slot.

> Start tight on the brass bell. Pull back slowly as the locomotive rolls forward. Reveal a loop of track on a kitchen table, with a teaspoon beside the tunnel. Hold the wide shot for the final second.

If the next cut needs a particular view of the table, use **first and last frames** and supply that wide shot as the ending. Match the proportions of the two stills first. A square close-up sets a square video, even if the final picture is wide. For a 16:9 cut, prepare both stills at 16:9.

## What changes in the request?

The [video model settings](https://github.com/orime-org/breatic/blob/c4b0f61977b6e950a9d934b3c06070508781d6d6/config/models/video/models.yaml#L2622-L2636) assign the opening frame a second job. It sets the aspect ratio. In the [WaveSpeed request tests](https://github.com/orime-org/breatic/blob/c4b0f61977b6e950a9d934b3c06070508781d6d6/packages/provider/src/media/wavespeed/__tests__/seedance-2.6.test.ts#L15-L32), a reference goes into `reference_images`. An opening still goes into `image`, the optional ending goes into `last_image`, and the request leaves out `aspect_ratio`.

That’s a useful check before spending another generation on prompt changes. Pause on the photo you’re about to upload. If you’d be happy to cut straight to it, use it as the first frame. If seeing it now would spoil the reveal, keep it as a reference.
