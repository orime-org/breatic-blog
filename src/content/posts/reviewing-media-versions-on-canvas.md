---
title: Keep feedback with the version it was written on
description: Annotate Canvas media in Breatic v0.0.44 and keep review threads tied to the image, clip or recording they describe.
date: 2026-12-07
category: Engineering
author: Breatic team
draft: false
---

A teammate marks a reflection in a still. You keep the Canvas node in place and replace the still with a new take. The node has the same name and connections, but the reflection has moved. Should the old mark still sit on the new image?

In Breatic v0.0.44, it doesn't. The thread stays on the node, but the editor shows it only when the node displays the media it was written on. Restore the earlier take from History and its threads come back into view. [See the v0.0.44 release notes](https://breatic.ai/changelog/v0.0.44/).

## Give the note a place

On an image, add a note for the whole image or mark a spot. The editor stores positions as fractions of the picture, so a pin in the lower-right corner stays there when the preview resizes. A note on video or audio can point to a moment or a range. On video, marks on the picture also belong to a specific frame. The note can describe a whole beat without drawing the same arrow over every frame of it. [See the released annotation format](https://github.com/orime-org/breatic/blob/v0.0.44/packages/shared/src/canvas/media-annotation.ts).

## Keep the node and the take separate

The Canvas document stores threads under the node, including replies and resolution. The thread metadata also records the node's media reference at the time it was written. When the annotation panel opens, it compares that reference with the media the node shows now. Changing the take does not delete the old thread. It takes it out of the current review. [See how the panel selects threads](https://github.com/orime-org/breatic/blob/v0.0.44/packages/web/src/spaces/canvas/media-annotation/media-annotation-list.ts).

New media nodes start with a shared map for their threads. Older nodes get that map when the collaboration service loads their Canvas. The service checks the stored document under a per-document lock before adding it. That way two people starting the first threads on an older node do not each create a competing map. [See how existing canvases get the map](https://github.com/orime-org/breatic/blob/v0.0.44/packages/collab/src/services/media-annotation-seed.ts).

Try leaving a note on a still, replacing its content with another image, then restoring the original from History. The node stays in place. The note only appears on the take it describes. [Open Breatic](https://breatic.ai/).
