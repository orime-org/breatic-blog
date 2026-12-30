---
title: Four shots from one camera position
description: A door, a ticket window and a clock give us a way to check the geography of a scene before we make the first video clip.
date: 2026-12-30T19:16:00+08:00
category: Engineering
author: Breatic team
draft: false
---

A woman steps into an empty train station. She hears a tap at the ticket window, turns to look, then checks the clock above the door she came through.

Draw those three shots separately and a small problem creeps in. In the first drawing the ticket window is on her right. In the second it's across the room. Where should she turn?

Start with one panorama and put the camera where she's standing.

## Give the room a landmark

In [Breatic v0.0.58](https://breatic.ai/changelog/v0.0.58/), choose **VR Image** on an image node. Try this with a 2:1 panorama.

> An empty railway station waiting room at dusk, seen from eye level in the center of the room. A red bench faces the platform windows. A brass ticket grille sits between the windows and a green entrance door. A round clock hangs high above the door. Continuous tiled floor, no people.

Right-click the result and choose **View VR image**. Drag until the green door is in front of you. Turn toward the grille, then keep turning until you come back to the door. Check where the clock ended up. If the model drew a second clock or split the door at the seam, this is a good time to catch it.

## Make a contact sheet

Face the platform and choose **Save views all around**. Four connected pictures appear on the canvas. Starting with the direction you're facing, the camera turns right a quarter turn between pictures.

Each picture covers 115° horizontally. The centers are 90° apart, so neighboring frames share a 25° strip. A corner of the red bench can appear on the right edge of one picture and the left edge of the next. That overlap lets you follow the same bench around the room.

Lay the pictures out in order. From the platform view, which way is the shorter turn to the grille? Use that direction when you write the shot.

## Look up for the clock

The four views stay level, even if you were looking up when you saved them. To frame the clock, tilt up, scroll to zoom until you can still see the top of the green door, then choose **Save current view**. Keep that piece of door in the shot. It tells the audience where the clock is.

All five pictures share a camera position. Turning around lets you see the back wall. To look over the ticket clerk's shoulder, you'd need a new camera position behind the grille.

## How the viewer takes the pictures

The [viewer](https://github.com/orime-org/breatic/blob/333d40f4253732e1cd1679d69fa57b1a2a850928/packages/web/src/spaces/canvas/panorama/PanoramaViewer.tsx#L110-L116) passes either the current view or four calculated directions to the same scene. The [view settings](https://github.com/orime-org/breatic/blob/333d40f4253732e1cd1679d69fa57b1a2a850928/packages/web/src/spaces/canvas/panorama/panorama-view.ts#L23-L31) set the saved frame to 1920 × 1080. The [four-view calculation](https://github.com/orime-org/breatic/blob/333d40f4253732e1cd1679d69fa57b1a2a850928/packages/web/src/spaces/canvas/panorama/panorama-view.ts#L66-L73) keeps the horizontal direction you picked and resets the tilt to zero.

Try saving the set again with the grille in the center. The edges of all four frames move together. The clock stays above the same door.
