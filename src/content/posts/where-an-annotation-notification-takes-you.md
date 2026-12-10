---
title: Where an annotation notification takes you
description: How Breatic checks who receives a mention and opens the thread in the Space where it was written.
date: 2026-12-10
category: Engineering
author: Breatic team
draft: false
---

A teammate writes “Can we give this shot a little more room?” on a video in Canvas and mentions you. If the notification only opens the project, you still have to find the right Canvas, the video, and the thread. The useful part of that message is where it was written.

In Breatic v0.0.46, mentions and replies in Document comments, Canvas sticky notes, and media annotations can appear in the notification bell. Selecting the notice opens the thread in its Space. [See the v0.0.46 release notes](https://breatic.ai/changelog/v0.0.46/).

## Let the editor describe the annotation

The comment lives in a collaborative Space document. When the editor writes the comment, it already knows the Space, the thread, and whom the author mentioned or replied to. It sends those references and an excerpt to the notification endpoint. The notification service does not reopen the collaborative document to reconstruct the comment.

That does not give the editor permission to notify arbitrary people. The endpoint requires permission to edit the project. The server takes the project’s current members as the source of truth, removes the author, and deduplicates the recipients. If you both mention and reply to the same person in one write, they get one mention notice, not two. [Read the released recipient checks](https://github.com/orime-org/breatic/blob/v0.0.46/packages/server/src/modules/notification/annotation-notices.service.ts).

## Wait for the right Space to open

A single project can contain many Spaces. When you select a notice, the Project page first waits for its Space list. It opens the referenced Space and leaves the thread reference for that Space to pick up when it is on screen. The Space consumes the request once, so a later rerender does not keep reopening the thread. If the Space has been removed, the app reports that it is gone. [Read how the client hands off the thread reference](https://github.com/orime-org/breatic/blob/v0.0.46/packages/web/src/features/annotation-mentions/annotation-open.ts).

The editor knows where the conversation happened. The server knows who belongs to the project. The notice uses both pieces of information to take you back to the conversation you were asked to join.
