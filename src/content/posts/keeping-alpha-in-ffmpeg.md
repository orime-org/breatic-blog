---
title: Where did the alpha go in FFmpeg?
description: A WebM file can have an alpha channel full of opaque pixels. Three stripes and a vignette show where to look when a background comes back.
date: 2026-12-16T17:54:00+08:00
category: Engineering
author: Breatic team
draft: false
---

The easiest way to catch a transparency bug is to hide something loud behind it. We use red.

Below are two exports of the same one-second clip, each with the same FFmpeg vignette applied. We placed both over blue. The first stripe of each clip contains bright red pixels with zero opacity. If you can see red there, something went wrong.

<img src="../images/ffmpeg-alpha-comparison.png" width="488" height="96" style="width:100%;height:auto;display:block" alt="Two clips separated by a white line. The left shows red, red and green stripes. The right shows blue, purple and green." />

**Left** — the hidden red came back. **Right** — blue shows through the first stripe and mixes with the half-transparent red in the middle. The green stripe stays opaque in both.

Both commands finished successfully. Both wrote VP9 WebM with `-pix_fmt yuva420p`. Decoding the first frame of each file and reading three bytes told us what happened.

## Make the failure visible

Run these commands in an empty directory in a POSIX shell. We used FFmpeg 9.1 with the libvpx VP9 decoder and encoder, plus `od` for reading bytes.

Start with two red stripes and one green stripe. Give them alpha values of 0, 128 and 255. The middle stripe catches a subtler mistake. A pipeline that turns every nonzero alpha value into 255 could pass a test with just the two outer stripes.

```sh
ffmpeg -v error -f lavfi -i \
  "color=red:s=240x96:r=10:d=1,format=yuva444p,\
drawbox=x=160:y=0:w=80:h=96:color=lime:t=fill,\
geq=lum='lum(X,Y)':cb='cb(X,Y)':cr='cr(X,Y)':\
a='if(lt(X,80),0,if(lt(X,160),128,255))'" \
  -c:v libvpx-vp9 -lossless 1 -auto-alt-ref 0 \
  -pix_fmt yuva420p source.webm
```

Now run the same edit twice. The first command sends the entire frame through `vignette`. The second sets the alpha plane aside and puts it back after the edit.

```sh
ffmpeg -v error -c:v libvpx-vp9 -i source.webm \
  -vf vignette -c:v libvpx-vp9 -lossless 1 \
  -auto-alt-ref 0 -pix_fmt yuva420p direct.webm

ffmpeg -v error -c:v libvpx-vp9 -i source.webm \
  -filter_complex \
  "[0:v]split[c][a];[a]alphaextract[mask];\
[c]vignette[lit];[lit][mask]alphamerge" \
  -c:v libvpx-vp9 -lossless 1 -auto-alt-ref 0 \
  -pix_fmt yuva420p split.webm
```

The placement of `-c:v libvpx-vp9` matters. Before `-i` it selects the decoder. After the input it selects the encoder. We specify both so that the read path handles the WebM alpha data too.

## Read the mask back

[FFmpeg’s `alphaextract`](https://ffmpeg.org/ffmpeg-filters.html#alphaextract) turns the alpha plane into a grayscale image. Nearest-neighbor scaling reduces our three equal-width stripes to one sample each. We take the first frame and print its three bytes in decimal.

```sh
for clip in source direct split; do
  printf '%s ' "$clip"
  ffmpeg -v error -c:v libvpx-vp9 -i "$clip.webm" \
    -vf 'alphaextract,scale=3:1:flags=neighbor' \
    -frames:v 1 -pix_fmt gray -f rawvideo - |
    od -An -tu1
done
```

```text
source    0 128 255
direct  255 255 255
split     0 128 255
```

The direct export has an alpha plane. Every sample in it says “opaque.” Even a lossless encode faithfully preserves that mistake.

To see where it happened, repeat the direct export with `-v verbose` in place of `-v error` and a fresh output filename. On our build, FFmpeg inserted two format conversions around the filter.

```text
yuva420p → yuv420p → vignette → yuva420p
```

The first conversion drops the alpha plane. The second can allocate a new plane, but the original values are gone. In the split graph, `[mask]` still has those values when [`alphamerge`](https://ffmpeg.org/ffmpeg-filters.html#alphamerge) copies them onto the darkened picture.

You can reproduce the comparison at the top of this page with the same two exports.

```sh
ffmpeg -v error -c:v libvpx-vp9 -i direct.webm \
  -c:v libvpx-vp9 -i split.webm \
  -filter_complex \
  "color=0x2962ff:s=488x96[bg];color=white:s=8x96,format=yuva420p[gap];\
[0:v][gap][1:v]hstack=inputs=3:shortest=1[fg];\
[bg][fg]overlay=shortest=1" \
  -frames:v 1 comparison.png
```

## When should the mask change?

A vignette changes the light on a subject. It should leave the silhouette alone. A blur over the whole layer should soften the silhouette too. Reattaching a sharp mask after blurring the picture would leave a hard cutout around a soft subject.

In [Breatic v0.0.50](https://breatic.ai/changelog/v0.0.50/), the [adjustment graph](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/ingest/src/jobs/op-args.ts#L202-L211) sends the mask around the color filters. If the edit includes a Gaussian blur, we apply that blur to the mask as well. A crop would need the same geometry on both branches. A time edit would need matching frames.

We also check the formats between filters. When [tone mapping a transparent ProRes edit](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/ingest/container/edit-command.ts#L60-L74), we use `gbrapf32le` for the linear RGB step. The extra `a` keeps the alpha plane available through that step. At the file boundary, [the WebM decoder and encoder options](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/ingest/src/probe-command.ts#L296-L322) handle alpha on the way in and out.

## What the regression test checks

Our [test clip](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/ingest/container/__tests__/alpha-container-ops.node.test.ts#L43-L44) has two halves, transparent red and opaque green. The middle stripe is an extra check for this experiment. The [export tests](https://github.com/orime-org/breatic/blob/49cce5197322854930f10fb77a6f2519f458373a/packages/ingest/container/__tests__/alpha-container-ops.node.test.ts#L127-L164) decode the finished video, then check that a pixel on the left has alpha below 16 and one on the right has alpha above 239. Those thresholds leave room for compression.

Three samples are enough to catch a missing mask in this clip. They say little about a moving edge. For a shot of a hand crossing the frame, we’d sample the alpha at the same coordinate before, during and after the hand passes. A mask stuck on frame one would look perfect in a still.
