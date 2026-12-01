---
title: Erasing part of a video without replacing the whole clip
description: Track from a chosen frame, map a model's output onto the source frame grid, and composite only the selected region while keeping the full clip and its audio.
date: 2026-12-01
category: Engineering
author: Breatic team
---

Suppose a person walks through the background of a shot. You want to remove them for a few seconds and keep the rest of the video, including the sound.

An erasing model can produce a replacement for that short interval. The editor still has to put it back in the right place: the correct frames, the correct pixels, and the original clip's duration.

Breatic's video eraser separates those jobs. A tracking step finds the selected object over time, a model fills the selected interval, and a compositor decides where that result is allowed to appear.

## Start tracking where the user made the selection

The clearest frame for selecting an object may be halfway through the interval. A tracker that accepts its prompt on the first frame needs a different input for that case.

We prepare a forward clip from the chosen anchor frame to the end of the interval. If the interval starts before the anchor, we also prepare a clip from its start through the anchor and play it backwards. SAM3 then sees the user's selection on frame zero of each input. The resulting tracks are joined into one chronological sequence of masks, stored as run-length encoded data. [Tracking runner](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/packages/worker/src/handlers/mini-tool/run-tracked-mask.ts)

Before accepting an erase request, the server checks that the completed tracking result belongs to the same source, selection, interval and presentation version. Changing the selection requires a matching analysis; an old mask cannot silently be reused for a different edit. [Admission checks](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/packages/domain/src/mini-tool/erase-expand-admission.ts)

## Keep two frame grids explicit

The source video and the model input need not have the same frame rate. Our eraser configuration caps the model grid at 30 fps. Higher-rate inputs are resampled for the model; the compositor still needs to know which result frame belongs on each source-grid frame.

The plan stores the selected range as frame indices and records the model grid separately. When preparing the mask video, each model slot reads the mask for the source frame it represents. When compositing, the mapping runs in the other direction: each source-grid frame in the range selects its model-result slot. [Frame mapping](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/packages/shared/src/mini-tools/model-grid.ts) · [Eraser configuration](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/config/mini-tools.yaml)

The compositor checks the model result's frame count against the planned count. A mismatched result fails the operation instead of being stretched to fit. The current configured eraser accepts a selected interval of 1–5 seconds; that limit applies to the edit, not the full output's duration. [Provider input limits](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/config/provider/media/video.yaml)

## Let the mask control the replacement

The model returns pictures for an interval. We composite those pictures through the tracked mask rather than replacing every pixel in those frames.

For a mask weight `m` between zero and one, the blend is:

```text
output = source × (1 − m) + generated × m
```

The matte is widened and feathered before blending. All three colour planes use the same mask weight. Frames outside the selected interval use the source picture; chunks that do not touch that interval never open the generated result. [Mask preparation and compositor](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/packages/ingest/container/model-recipes.ts)

This is a rule about which pictures feed the output. The pipeline encodes the output, so it does not promise that untouched regions remain byte-for-byte identical to the input file.

## Join the pictures with the original audio

The eraser runs without copying model audio. Once the composite chunks are ready, a final stitch joins them over the full video grid and takes audio from the original source. If the pictures came from a prepared editing file, the original remains a separate audio input. [Erase execution](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/packages/worker/src/handlers/mini-tool/run-model-tools.ts) · [Stitch recipe](https://github.com/orime-org/breatic/blob/be60e9391510fccf1bb6eb76f5cf885b8448fbf2/packages/worker/src/handlers/video-presentation-recipes.ts)

The replacement is short, but the resulting clip keeps the full sequence and its audio. Tracking quality and the model's fill still determine how convincing the edit looks. The editor's job is to keep that local edit in the place the user selected.

This article describes the implementation selected for Breatic v0.0.39 at the fixed source revision linked above.
