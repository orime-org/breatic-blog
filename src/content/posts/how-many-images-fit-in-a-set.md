---
title: How many images fit in a set?
description: One lamp, six rooms, and a ninth reference photo that leaves room for only five results.
date: 2026-12-23T19:46:00+08:00
category: Engineering
author: Breatic team
draft: false
---

You have a product shot of a brass lamp. You want six photos for a catalogue, each showing the lamp in a different room. You add eight reference photos, then find a ninth with exactly the right evening light. Adding it brings the maximum number of results down to five.

Where did the sixth photo go?

## Count the lamp first

In [Breatic v0.0.56](https://breatic.ai/changelog/v0.0.56/), **Make a set** uses a model that counts every picture in a request, including the ones it makes. The [limit is 15 pictures](https://github.com/orime-org/breatic/blob/335b74f9252c6367eaeb9ddd7a1aac73c253c055/packages/shared/src/mini-tools/tools.ts#L426-L440). The lamp takes the first spot.

- **No extra references** leave room for up to 14 new pictures.
- **Three references** leave room for 11.
- **Eight references** leave room for six.
- **Nine references** leave room for five.

These are upper limits. A run can return fewer pictures. If you need six, start by reserving six spots. That leaves eight for references, so you can replace a near-duplicate with the evening shot or describe the light in the prompt.

> Show the brass lamp in a study, a bedroom, a kitchen, a hallway, a library and a dining room. Keep the shape of the shade and the height of the stand consistent. Use warm light coming in from a window on the left.

## Storyboard a café scene

The lamp moves from room to room. For a storyboard, try keeping the room still and moving the camera. Select a picture of the café on the canvas, choose **Make a set** and set the maximum to **3**. You can try this with just the original picture.

> Make three separate shots of this café. Start with a wide shot from the doorway looking towards the counter. Then look back at the entrance from behind the counter. For the third shot, look down from above the tables. Keep the red stool at the end of the green counter nearest the window, with the brass lamp directly above it.

Pick landmarks you can see in your own picture. A reverse shot can put the stool on the other side of the frame. Check that it still sits under the lamp at the window end of the counter. The model has to imagine parts of the room outside the original frame.

## Try three looks for one character

Suppose a courier walks into the café. To choose a costume, start a new set with a full-length picture of the courier. Keep the maximum at **3** and hold the pose and framing steady so you can compare the outfits side by side.

> Make three separate full-length portraits of the same courier facing the camera. Keep the face, short black hair, yellow shoulder bag and plain grey background the same. Dress the courier in a denim jacket in the first picture, a red raincoat in the second and a padded winter coat in the third.

Once you pick an outfit, use that picture to start another set. Ask for front, side and back views in the same outfit. Check details like which shoulder the bag hangs from before using the views as a character sheet.

## The same rule in two places

The canvas [subtracts the selected references](https://github.com/orime-org/breatic/blob/335b74f9252c6367eaeb9ddd7a1aac73c253c055/packages/web/src/spaces/canvas/mini-tool/mini-tool-view.ts#L223-L227) from the maximum of 14. If you ask for four pictures and add nine references, the request still says four. If you ask for fourteen and add the same references, the [canvas sends five](https://github.com/orime-org/breatic/blob/335b74f9252c6367eaeb9ddd7a1aac73c253c055/packages/web/src/spaces/canvas/mini-tool/__tests__/batch-seven-view.test.ts#L119-L125).

The server checks the total independently. The [boundary tests](https://github.com/orime-org/breatic/blob/335b74f9252c6367eaeb9ddd7a1aac73c253c055/packages/domain/src/model-catalog/__tests__/series-image-total.test.ts#L32-L42) keep the source and nine references fixed, then change just one number. Five results pass validation. Six fail. That pair catches an easy counting mistake — forgetting the image already on the canvas.

## Keep the set or work on one room

The pictures from a run land together on one canvas node. Restoring that run from history brings back the whole set. If you like the library shot and want to try a different wall colour, you can [split the results into separate nodes](https://github.com/orime-org/breatic/blob/335b74f9252c6367eaeb9ddd7a1aac73c253c055/packages/web/src/spaces/canvas/split-node-results.ts#L38-L57) once you have at least two successful pictures. They appear in a group to the right, each connected to the original node.

If you want to separate the lamp from the library wall, select that one picture and choose **Split into layers**. You can specify which parts to separate. The result is a base image and transparent layers, up to 100 images including the base. The 15-picture limit belongs to **Make a set**.
