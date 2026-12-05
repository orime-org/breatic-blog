---
title: Compare film styles for the same still image
description: Keep the scene fixed, browse styles by category, and switch back to the one already in your prompt in Breatic v0.0.43.
date: 2026-12-05
category: Product Updates
author: Breatic team
draft: false
---

Say you want a still of a diner at closing time. A person leans against the counter, a cup of coffee sits under the lights, and rain catches the light in the front window. The scene is clear. You still have to decide how it should look.

For that choice, try keeping the scene description fixed and changing the style. You can compare what happens to the edges around the figure, the reflection on the counter, and how much of the window stays visible in shadow.

## Start with a category

In Breatic v0.0.43, open the image generation panel in Canvas and choose **Film styles**. The menu opens on the styles themselves. Select a category to narrow the list, then scan the thumbnails four at a time across each row. The category controls stay in view as you scroll, so you can change direction from wherever you are in the list.

Use the thumbnails to shortlist two treatments. For the diner, you could compare a painted look with a print treatment and pay attention to how each handles the small pools of light. The thumbnails help you choose what to try. Check the generated still for how the style lands on your own scene. [See the v0.0.43 release notes](https://breatic.ai/changelog/v0.0.43/).

## Reopen the style you already picked

Once you have added a style, its thumbnail sits in the prompt. Open the list from that thumbnail and the menu highlights the current style and brings it into view. From there, choose another style to replace it. Your scene description stays in the prompt, so you can keep using the same starting point as you compare results. [See the released style menu](https://github.com/orime-org/breatic/blob/v0.0.43/packages/web/src/spaces/canvas/generate/TemplateMenu.tsx).

If you are comparing two looks, keep your model and aspect ratio the same as well. Then look at one part of the image you care about. In the diner still, that could be whether you can read the face under the counter light. You can go back to the prompt thumbnail and try the other style if the first makes that detail harder to see. [Try it in Breatic](https://breatic.ai/).
