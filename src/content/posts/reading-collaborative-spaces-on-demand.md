---
title: Reading collaborative documents and canvases on demand
description: Give the model a map of the project, then let the browser read the specific blocks or nodes the agent asks for.
date: 2026-12-03
category: Engineering
author: Breatic team
draft: false
---

A storyboard is open on the canvas. The character notes are in a document in the same project, but its tab is closed. You ask the agent to check whether a frame matches the character description. It needs two pieces of context: the frame on the canvas and the relevant passage in the document.

In Breatic v0.0.40, a turn starts with a list of the project's Spaces, the current Space, and the IDs of any selected canvas nodes. The agent can ask for the content it needs by ID. A request can cover a whole document, a range of numbered blocks, a whole canvas, or specific canvas nodes. The same request can name more than one Space. The [tool schema](https://github.com/orime-org/breatic/blob/37c4b418e8eb775f8f9a42b7182def0ce18ff540/packages/domain/src/agent/tools/request-space-content.ts) checks the list and rejects a block range on a canvas or a node selection on a document.

## Let the project page read the document

The model's tool call pauses the turn. The server records the pending request and announces it to the user's project connections. The page watcher lives with the project page, so it can answer even if the Agent panel is showing another conversation. The page discovers pending reads when it opens or returns to view, which gives it a way to pick up a request after missing the notification. The [watcher code](https://github.com/orime-org/breatic/blob/37c4b418e8eb775f8f9a42b7182def0ce18ff540/packages/web/src/stores/space-read-watcher.ts) handles both paths.

If the page already holds a synchronized Yjs document, it can read that state directly. For a Space it doesn't hold, the [reader](https://github.com/orime-org/breatic/blob/37c4b418e8eb775f8f9a42b7182def0ce18ff540/packages/web/src/pages/project/chat/space-request-read.ts) opens a temporary read-only collaboration connection. Each Space gets its own Yjs document and provider for that read. The provider and document are torn down when the read finishes. An unopened Space can be queried without opening an editor tab or taking an editing seat.

When the page returns the content, the server resumes the same turn. Two tabs can hear about the same request. An answer is tied to the outstanding tool call, so a second answer cannot resume it again. A user message can also take precedence while the read is pending.

## Make a partial read visible to the model

A request has one character budget across all the Spaces it asks for. The browser packs the results in the order requested, within the remaining budget. If it runs out of room, the result says what was cut short, so the model can make a narrower follow-up request. A document range keeps the block numbers used by the whole document. Blocks 12 through 15 still start at block 12 when read on their own, so a later edit proposal can refer back to the same block.

A result can also say the Space disappeared, timed out, or has a type this reader doesn't cover. This path reads Documents and Canvases. A Timeline, 3D, or Motion Space can appear in the project list without yielding content through this tool.

The [server integration tests](https://github.com/orime-org/breatic/blob/37c4b418e8eb775f8f9a42b7182def0ce18ff540/packages/server/src/__tests__/integration/space-reads-on-demand.integration.test.ts) exercise resuming a paused read, sharing one budget across Spaces, and rejecting an edit proposal for a block the conversation hasn't read. That last check matters when a long document is clipped: the agent can ask for the next section, then propose a change to a block it has actually seen.
