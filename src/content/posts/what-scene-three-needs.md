---
title: What scene three needs from scene two
description: A brass key changes hands in a three-scene drama. How do you keep it in the same hand across a cut?
date: 2026-12-12T17:22:00+08:00
category: Product Updates
author: Breatic team
draft: false
---

A hotel clerk slides a brass key across the counter. A guest catches it in her left hand. Cut to a close-up of the guest opening her fist. The key is in her right hand.

The face looks right. The coat looks right. The cut still feels wrong.

A portrait can tell a video model who the guest is. The preceding clip shows which hand actually caught the key. That difference explains why Breatic gives the two references different paths through a short drama.

## Plan the cuts on paper

Try giving the Agent this scene to break down before generating any video.

> A guest asks for the key to room 12. The clerk slides it over. She catches it, turns the tag over and sees her own name scratched into the brass. Keep the name hidden until the final shot.

The [storyboard skill](https://github.com/orime-org/breatic/blob/v0.0.48/skills/script-to-storyboard/SKILL.md) asks the Agent to split the action into beats and describe the framing, camera, action, sound and duration of each shot. Here's one way to group those beats into three scenes at the same counter.

1. **The request.** A wide shot establishes the empty lobby. The guest asks for room 12. End on the clerk's fingers pushing the key toward her.
2. **The catch.** Follow the key across the counter. Her left hand closes over it. The metal stops scraping. Hold on the closed fist.
3. **The reveal.** Start on that fist. She opens her fingers and turns the tag over. Cut to her reaction.

Now imagine moving the reveal into scene two. Scene three needs a different opening, and you can spot that before spending a generation on it.

## One shared picture, two handoffs

The [episode template](https://github.com/orime-org/breatic/blob/v0.0.48/packages/shared/src/canvas/templates/short-drama-episode.ts) starts with three vertical, 15-second video nodes with sound. One written script feeds all three. The guest's picture also goes directly to all three, so the third scene still has the original portrait even if the second scene ends on a hand.

The video references follow a shorter path. Scene two receives the first clip. Scene three receives the second. The Agent's instructions ask each scene to continue from the previous clip's last frame. The template passes the preceding video as a reference, so the model can see the hand, the angle of the counter and where the key came to rest.

That gives the model context. It can still switch hands.

## Review the seam

Before joining the clips, compare the end of scene two with the start of scene three. If the catch came out right-handed, decide whether that matters to the story. You might keep the take and change the opening of scene three to match it. If the left hand matters, fix the catch first. Otherwise you're asking the next clip to continue from a frame you already intend to replace.

The [short-drama workflow](https://github.com/orime-org/breatic/blob/v0.0.48/skills/short-drama/SKILL.md) is one of the creative skills in [Breatic v0.0.48](https://breatic.ai/changelog/v0.0.48/).
