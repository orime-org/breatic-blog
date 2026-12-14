---
title: How a read-only connection can leave a comment
description: A reviewer can circle a detail on the canvas without moving the image. Here’s how Breatic gives those two actions different permissions.
date: 2026-12-14T12:50:00+08:00
category: Engineering
author: Breatic team
draft: false
---

A designer sends a poster to a client for review. The client wants to point at a tiny date in the corner and ask, “Should this say Friday?” The designer wants that question to appear on the canvas, right beside the date. Neither of them wants a stray drag to move the poster.

In [Breatic v0.0.49](https://breatic.ai/changelog/v0.0.49/), the designer can invite the client as a **Commenter**. The client can leave a note, reply to a thread and resolve it. The poster stays out of reach.

That sounds simple until you look at what gets saved. The poster’s position and the note both live in a shared document. How do you give someone permission to change one without giving them permission to change the other?

## Follow the question onto the canvas

The client’s connection to the shared document stays read-only. It receives updates as the designer works. When the client sends the question, the page uses that same connection to send a different kind of message: a request to add an annotation.

The collaboration service handles the request in three steps.

1. It gets the author’s identity from the connection and checks whether their [project role](https://github.com/orime-org/breatic/blob/v0.0.49/packages/shared/src/types/role.ts) allows comments.
2. It checks the target of the request. A reply, for example, needs a thread to reply to.
3. It writes the accepted change to the shared document itself. The designer sees the question arrive through ordinary document sync.

An editor’s comments go through the [same request handler](https://github.com/orime-org/breatic/blob/v0.0.49/packages/collab/src/services/annotation-rpc.ts). That matters when the conversation gets a little more complicated.

## Who can change “Friday” to “Thursday”?

Suppose the designer checks the calendar and replies, “It’s Thursday.” The client can correct their own question. The designer can update the poster. Even the project owner can’t silently rewrite the client’s words.

The [rule for edits and deletions](https://github.com/orime-org/breatic/blob/v0.0.49/packages/shared/src/annotation-rights.ts) fits in a few lines. Only the author can edit the text. The author or the project owner can delete it. The page uses that rule to decide which controls to show, and the collaboration service checks it again when a request arrives.

## Try it with a second window

Invite a teammate as a Commenter and open the poster side by side. Have them ask about the date, then move the poster from the editor’s window. They should see it move, even though they can’t move it themselves.

That’s the useful distinction in a live review. Both people can see the work change, and both can carry on the conversation. The designer still decides where the poster goes.
