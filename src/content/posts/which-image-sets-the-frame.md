---
title: Which image sets the frame in Muse Image 2?
description: A square photo of a lamp and a wide shot of a room can give you two different frames. Here’s when to use Auto and when to pick a ratio.
date: 2026-12-19T18:46:00+08:00
category: Product Updates
author: Breatic team
draft: false
---

You have a wide photo of a reading room and a square product shot of a red lamp. You want to put the lamp on the table by the window. The lamp looks right, but the picture comes back square. Half the room is gone.

Before rewriting the prompt, check which picture came first.

## Give the room the first slot

In [Breatic v0.0.53](https://breatic.ai/changelog/v0.0.53/), Muse Image 2 starts an image edit with the aspect ratio set to **Auto**. With several input images, Auto follows the shape of the **first** one.

Put the 16:9 room photo first and the square lamp photo second. Try this prompt:

> Keep the wide view of the reading room in image 1. Place the red lamp from image 2 on the table by the window. Match the direction of the afternoon light and keep the chair on the left in view.

The first image sets the proportions. The prompt tells the model which details matter inside that frame. Auto alone won’t keep the chair in the picture.

If you put the lamp first instead, Auto asks for a square. Changing the resolution from 1K to 2K still gives you a square.

## When the layout decides

Now imagine you need two versions of the same room for a campaign. One goes behind the headline on a website. The other fills a phone screen.

Keep the inputs in the same order so that “image 1” and “image 2” still mean the same thing. Choose **16:9** for the banner and ask for empty wall space on the left. For the phone version, choose **9:16** and ask for the lamp, tabletop and window to line up vertically. That gives you a chance to compose each shot for its destination.

A third picture might have the warm grain and colors you want. Place it in the style references. The [edit settings](https://github.com/orime-org/breatic/blob/60c588b929da6162114022258775642ca2d295b2/config/models/image/models.yaml#L877-L929) reserve up to seven inputs for pictures to edit or combine and three for style.

## A detail for developers

Treat the list of images as ordered data. Sorting attachments by filename can change the requested frame while leaving the prompt and every file untouched. It can also swap the objects that numbered references point to.

The [multi-image test](https://github.com/orime-org/breatic/blob/60c588b929da6162114022258775642ca2d295b2/packages/provider/src/config/__tests__/muse-image-2.test.ts#L106-L111) checks the same pair of inputs with Auto and a fixed 16:9 ratio. The two settings even change which providers can handle the request. If you’re investigating a surprising result, record the image order and the aspect ratio alongside the prompt.
