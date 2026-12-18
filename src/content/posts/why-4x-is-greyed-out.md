---
title: Why is 4× greyed out for this logo?
description: A small logo can sit inside a very large transparent PNG. Here’s how to work out which upscale sizes will fit and when to crop.
date: 2026-12-18T18:15:00+08:00
category: Engineering
author: Breatic team
draft: false
---

A designer sends you a transparent PNG of a white wordmark. You need a larger copy for the closing frame of a film. You open **Upscale**, choose **Lossless**, and find that 2× is available but 4× is greyed out.

The lettering takes up barely a third of the preview. How can it already be too big?

Look at the dimensions of the PNG. The designer exported the entire 3000 × 2000 artboard, including the empty space around the letters.

## Count the empty pixels

In [Breatic v0.0.52](https://breatic.ai/changelog/v0.0.52/), the Lossless option has a [limit of 67,108,864 output pixels](https://github.com/orime-org/breatic/blob/3d4125a4a92cd047ffb8d9e8ab0af7df7b666ac7/config/models/image/models.yaml#L1299-L1317). A fully transparent pixel counts just as much as a white one. The [size check](https://github.com/orime-org/breatic/blob/3d4125a4a92cd047ffb8d9e8ab0af7df7b666ac7/packages/shared/src/mini-tools/derive.ts#L457-L467) needs only the width, height and scale factor.

The original artboard has six million pixels. Doubling both dimensions gives you 6000 × 4000, or 24 million pixels. That fits.

At 4× the result would be 12,000 × 8000. That’s 96 million pixels. Multiplying each side by four gives you **sixteen times the area**.

## Should you crop it?

If the wordmark is a separate layer that you’ll position yourself, crop a copy of the PNG to the artwork. Leave room for any soft shadow or glow. A 1500 × 500 crop at 4× gives you a 6000 × 2000 layer, comfortably inside the limit.

If the designer used the transparent margins to place the wordmark precisely over a shot, cropping throws away that alignment. Keep the full artboard and use 2×. It gives you the same 6000-pixel frame width as the cropped example, but the letters occupy a much smaller part of it.

In either case, leave **Keep transparent background** on. Put the result over a dark frame and a bright one. Check the fine edges of the letters and the spaces inside them. A white fringe can disappear completely against a white preview.

## Why the controls change with the method

Try switching from Lossless to Natural texture. The panel now offers output sizes such as 4K. That choice sets the long edge to 4096 pixels. On a 3000-pixel-wide landscape image, it’s a much smaller enlargement than 4×.

The [tool definition](https://github.com/orime-org/breatic/blob/3d4125a4a92cd047ffb8d9e8ab0af7df7b666ac7/packages/shared/src/mini-tools/tools.ts#L255-L281) gives each method its own settings. The server checks them again before creating a task. One [regression test](https://github.com/orime-org/breatic/blob/3d4125a4a92cd047ffb8d9e8ab0af7df7b666ac7/packages/server/src/__tests__/routes/mini-tools.test.ts#L506-L516) starts with a 6000 × 4000 image and requests 2×. The request stops before the task is created.

That test lands on exactly the same 12,000 × 8000 frame as our original 4× attempt. Next time a size is greyed out, check how much of that frame you actually need to keep.
