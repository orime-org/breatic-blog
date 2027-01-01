---
title: Leave a gap between the hand and the dog
description: A few inches separate two moments in a storyboard. Use a pose image to show a dog deciding whether to come closer.
date: 2027-01-01T20:50:00+08:00
category: Engineering
author: Breatic team
draft: false
---

The first frame of the scene is a woman kneeling on a platform, holding out her hand to a stray dog. In the second frame the dog takes a step and touches her palm with its nose.

A lovely picture of the woman petting the dog would spoil the first shot. The whole story is in the little patch of daylight between her fingers and its nose.

## Block the first frame

In [Breatic v0.0.59](https://breatic.ai/changelog/v0.0.59/), right-click a fresh image node and choose **Make pose image**.

1. Put a person on the left. Choose **Kneel** and set **Facing** to **Right**.
2. Choose **Add animal**, then **Dog**. Put the dog on the right, facing left.
3. Move the wrist down to the height of the dog's muzzle. Leave about a hand's width of empty space. If the arm covers the torso, move the elbow out a little.
4. Click **Create**. Look at the small picture on the canvas. Can you still see the gap at that size?

If the two silhouettes touch, reopen the pose image and move the dog back. You can make that decision before spending a generation on the lighting or the clothes.

## Give the model the diagram

Connect the pose image to a second image node. In the second node's prompt, type **@** and select the pose image. Keep the mention in place and add this direction.

> Side view, wide shot on an empty railway platform after rain. A woman in a yellow raincoat kneels on the left, palm open. A small brown dog watches her from the right. A strip of bright wet pavement is visible between her fingertips and the dog's nose. Both figures fit in the frame.

Hover over the mention to inspect the note that goes with the picture. Breatic [describes the figures from left to right](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/packages/web/src/spaces/canvas/pose/pose-words.ts), including which way each one faces. The [English note](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/locales/en.json) also explains what the colors mean. A red arm and a blue arm help distinguish left from right. The raincoat can have two yellow sleeves.

## Let the dog make the move

Keep the first picture. For the next beat, set up a second pose with the dog one step closer. Keep the woman's wrist where it was. Change the sentence about wet pavement to “The dog has stepped forward and its nose just touches her open palm.”

Compare the two pictures side by side. A pose reference leaves room for the model to improvise. Check which figure closed the gap. If the woman reached forward instead, the dog never made its choice.
