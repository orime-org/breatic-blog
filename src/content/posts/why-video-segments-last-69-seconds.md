---
title: Why 69 seconds of video?
description: A 20 MB request limit, a burst of extra bits, and the small change that lets a running job split an oversized segment.
date: 2026-12-22T15:45:00+08:00
category: Engineering
author: Breatic team
draft: false
---

Imagine asking for a transcript of a ten-minute interview. The first minute is a locked shot of someone talking. Then the camera turns toward a window, the light changes, and a crowd comes into view. Two clips of exactly the same length can take very different numbers of bytes to encode.

That matters when a video analysis request has a hard size limit. You can split the interview into equal lengths and still have one piece that doesn’t fit. Retrying the same cut with the same settings can put you right back where you started.

In [Breatic v0.0.55](https://breatic.ai/changelog/v0.0.55/), the long-video planner makes two decisions. It uses the byte budget to choose an initial duration. Then, if an encoded piece still comes back too large, the job can change its plan while it’s running.

## Where 69 comes from

Take the [shipping video profile](https://github.com/orime-org/breatic/blob/fb202a6fc1bd03d448243c6125950320cc966b4d/config/understand.yaml#L41-L80). When the caller allows the full 20,000,000 bytes per segment, the calculation goes like this.

1. Reserve 5% for container overhead. That leaves 19,000,000 bytes.
2. Convert to bits and subtract the 4,000,000-bit video buffer allowance. That leaves 148,000,000 bits.
3. Budget 2,000,000 bits per second for video and 128,000 for audio. Divide 148,000,000 by 2,128,000 and round down.

That gives us **69 whole seconds**. One extra second would put the estimate 960,000 bits over budget. A caller with a smaller byte limit gets a shorter starting interval. Your original interview can still be ten minutes long.

## What happens to one oversized piece

Suppose the encoder reports that the interval from 01:09 to 02:18 is too large. The planner divides that interval into two pieces.

| Piece | Starts at | Ends just before |
| --- | --- | --- |
| First | 01:09.000 | 01:43.500 |
| Second | 01:43.500 | 02:18.000 |

The split point belongs to the second piece. The two intervals cover the same span of the original recording, so the next piece still starts at 02:18. The [split calculation](https://github.com/orime-org/breatic/blob/fb202a6fc1bd03d448243c6125950320cc966b4d/packages/domain/src/understand/long-media-segmentation.ts#L411-L429) uses integer microseconds to keep those boundaries exact.

## The bug was in the handoff

By the time the encoder knows the size, the job is already running. A worker that accepts a revised plan only during the planning phase can reject the very change that would let the job proceed.

The [regression test](https://github.com/orime-org/breatic/blob/fb202a6fc1bd03d448243c6125950320cc966b4d/packages/domain/src/understand/__tests__/long-media-split-run.test.ts#L198-L208) starts with a running job and an oversized piece. It checks the order of two requests. The planner submits the replacement intervals, then asks the worker to run them in the same pass. The job stays pending while that work happens.

There’s one more wrinkle. Another attempt might already have replaced the same piece. When a plan update is refused, the [planner reads the current segment list](https://github.com/orime-org/breatic/blob/fb202a6fc1bd03d448243c6125950320cc966b4d/packages/domain/src/understand/long-media-segmentation.ts#L259-L304) to see whether the original piece has already been superseded. If it’s still there, the planner checks the job state before reporting the failure.

A deadline can still expire, and there’s a cap on the number of pieces. But when a single interval is too large, the system can now try a smaller cut while you keep the full interview intact.
