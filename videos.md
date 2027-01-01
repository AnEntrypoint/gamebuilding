---
title: Videos
---
# Videos

Six short narrated videos, in order. They follow the pages on this site, and each one ends where its page begins. The voice is synthetic, and the captions are in the picture and in a caption track. Graphs marked as examples use made-up numbers.

## 1. From a request to a played game

<video controls playsinline preload="none" poster="videos/01-from-request-to-played.jpg">
<source src="videos/01-from-request-to-played.mp4" type="video/mp4">
<track kind="captions" src="videos/01-from-request-to-played.vtt" srclang="en" label="English">
<a href="videos/01-from-request-to-played.mp4">Download the video</a>
</video>

Turn a loose sentence into lines you can test, see the test fail, fix the cause, play it, and report only what you saw. (1:22) Read more: [scope and teamwork](references/scope.md).

<details><summary>Transcript</summary><p>A game request usually arrives as one loose sentence. Like this one: make the old lift feel better. Before you build, picture the moment as the player, in the present tense. I see the yellow catch turn away. I step through without snagging. And if I miss the lift, I can call it back. You can test every part of that. You cannot test: a weathered lift. Sort the request into four piles: keep, change, free to choose, and unknown. A guess is not a requirement. Then write one line for each outcome, so a test can fail it. If the request says all the doors, list every door. Run the test before you change anything. It should fail. A check you never saw fail proves nothing. Now find the cause. The gate is folded, but its handle still sticks out into the way. Fix that one thing, and run the same test again. Then play it like a new player. The normal path first. Then fail, cancel, retry, reload, come back later, and use touch. Compiled is not played. Last, report only what you saw. Not: everything is fixed. Say: the front roller stayed in place for a full cycle, seen from the left. The rear is not checked yet. Scope, fail, fix, play, report. The scope and review pages have the full checklists.</p></details>

## 2. One state, clear cues

<video controls playsinline preload="none" poster="videos/02-one-state-clear-cues.jpg">
<source src="videos/02-one-state-clear-cues.mp4" type="video/mp4">
<track kind="captions" src="videos/02-one-state-clear-cues.vtt" srclang="en" label="English">
<a href="videos/02-one-state-clear-cues.mp4">Download the video</a>
</video>

Drive the light, the sound, the prompt and the collision from one game state, then test the moments in between. (1:18) Read more: [gameplay](references/gameplay.md).

<details><summary>Transcript</summary><p>This gate looks open. The player walks in, and stops. That is a bug, even if nobody reports it. One state should drive everything: what you see, what you hear, what the prompt says, what you may do, and what blocks you. Here the lamp turns green on a timer, but the gate is still moving. For half a second the game says go, and means no. Two clocks always drift apart. So tie the lamp, the sound and the collision to the gate itself. Ready means ready. And do not say it with colour alone. In greyscale, these two lamps look the same. Add a shape, a position, or a movement. Test the moments in between, because that is where things break. Interrupt it. Reverse it. Hold the button through the change. Walk in sideways. With two players, decide what is shared. The gate is one gate, for everyone. The prompt belongs to the one who is standing there. Someone who joins late sees the gate as it is now, with no old sounds replayed. On a phone, make buttons at least forty eight pixels, near the thumbs, and leave the middle of the screen to the player. Ask this of every cue: does a new player know what it is, what to do, and when, without a hint? The gameplay and interface pages go further.</p></details>

## 3. Build it from the job

<video controls playsinline preload="none" poster="videos/03-build-it-from-the-job.jpg">
<source src="videos/03-build-it-from-the-job.mp4" type="video/mp4">
<track kind="captions" src="videos/03-build-it-from-the-job.vtt" srclang="en" label="English">
<a href="videos/03-build-it-from-the-job.mp4">Download the video</a>
</video>

Start from what a thing does, prove it fits with plain blocks, then add detail, surface and motion. (1:13) Read more: [models and characters](references/models.md).

<details><summary>Transcript</summary><p>Before you model a thing, ask what job it does. Where do hands go? What carries the weight? Where does the closed part go when it opens? Take this gate. The opening is two metres forty. Each folded side takes thirty two centimetres, and a handle sticks out six. That leaves one metre seventy. The job needs one metre eighty. So it fails, before you model a single detail. Never shrink the collision to rescue it. Change the design. Block it first, in real metres, with plain shapes. Check the outline from the game camera, at the size the player will see. If it only reads with paint on it, the big shapes are wrong. Rigid parts keep their size. When a folding lattice gets narrower, it gets taller. Put each part’s origin on the pin it turns around. And build collision from a few simple blocks, never one block across an opening. Characters follow the same order: shape, joints, weights, then motion. And lock a planted foot until it lifts. A sliding foot gives the whole thing away. Then turn it slowly under one light, and look for what gives it away. The models and characters pages have the numbers and the traps.</p></details>

## 4. Make it look right, in order

<video controls playsinline preload="none" poster="videos/04-make-it-look-right.jpg">
<source src="videos/04-make-it-look-right.mp4" type="video/mp4">
<track kind="captions" src="videos/04-make-it-look-right.vtt" srclang="en" label="English">
<a href="videos/04-make-it-look-right.mp4">Download the video</a>
</video>

Fix your views, then improve scale, direct light, bounce, shadows, surfaces and the final image, one step at a time. (1:22) Read more: [look](references/look.md).

<details><summary>Transcript</summary><p>Here is one room, twice. Nothing was remodelled. Only the light changed. First, fix your views: the first frame, the worst shadow, a close-up, and the busiest moment. Change one thing at a time, then look at the same views again. Start with one main light that has a reason. Here, the sun through a window. Then add small pools, each from something you can see, like a lamp. Switch each light off on its own. If nobody misses it, leave it off. Next comes bounce. Real light picks up colour. Put a white block next to a red wall, and the block turns a little red. If the block stays plain grey, all you have is a flat fill. Do not fix that by making the whole room brighter. A closed room with one lamp should still have dark corners. Shadows hold things to the floor: tight where they touch, softer further away. Without one, a crate seems to float. Then the surfaces. Paint is not metal, and roughness decides how wide a highlight spreads. Last, the picture itself. Turn bright light into screen colours once, at the end, so the window keeps its shape. Then move the camera, and watch for shimmer. And check it on a phone. Scale, direct light, bounce, shadows, surfaces, image. The look page has twenty four checks, each with its own proof.</p></details>

## 5. Find what makes it slow

<video controls playsinline preload="none" poster="videos/05-find-what-makes-it-slow.jpg">
<source src="videos/05-find-what-makes-it-slow.mp4" type="video/mp4">
<track kind="captions" src="videos/05-find-what-makes-it-slow.vtt" srclang="en" label="English">
<a href="videos/05-find-what-makes-it-slow.mp4">Download the video</a>
</video>

Measure the same way every time, read the symptom, prove the cause by taking things away, then fix the real limit. (1:27) Read more: [performance](references/performance.md).

<details><summary>Transcript</summary><p>At sixty frames a second, each frame has sixteen point seven milliseconds. Miss that, and the player feels it. Do not trust a single number. Walk the same route, with the same camera, on the same device. Take at least three runs, of sixty frames or more. These two runs have the same average. But only one of them stutters. So report the middle frame, the slowest five percent, and the worst. Now read the symptom. It freezes once, the first time you see something: that thing was not ready. It is slow only when you walk: detail is being swapped or rebuilt. It is slow in mist or behind glass: the same pixels are being painted again and again. Prove it by taking away. Switch one thing off, in a copy, and measure again. If the time comes back, you found it. If nobody misses it, leave it off. Then match the fix to the limit. Too many triangles: simplify, and draw copies together. Too many pixels: use fewer layers. Too much thinking: do it less often. Fewer triangles is not a faster game. Neither is a smaller file. Those are separate claims, so report the one you measured. When a phone struggles, cut far detail, spare shadows and decoration first. Never cut what warns the player. Measure, take away, fix, and measure the same way again. The performance page has the symptom table and the budgets.</p></details>

## 6. Hand it to an agent

<video controls playsinline preload="none" poster="videos/06-hand-it-to-an-agent.jpg">
<source src="videos/06-hand-it-to-an-agent.mp4" type="video/mp4">
<track kind="captions" src="videos/06-hand-it-to-an-agent.vtt" srclang="en" label="English">
<a href="videos/06-hand-it-to-an-agent.mp4">Download the video</a>
</video>

Install the skill, ask in your own words, split a big job, and read the report with care. (1:18) Read more: [install and commands](README.md#install-in-claude-code).

<details><summary>Transcript</summary><p>Everything in this series also comes as one skill, for a coding agent. In Claude Code, it takes two lines. Add the marketplace, then install the plugin. Using another agent? Point it at the skill file. Then ask in your own words. The main command takes the whole request. The others stay narrow. Beautify works on light and materials. Optimize makes lighter copies. Remix redesigns a model. For a big job, superagent splits the work. One row for each outcome, one owner for each file, and one lead who plays the finished game. Your models stay safe. The original is never overwritten. A new version waits beside it, until it passes its checks and you have seen it in the game. Some steps always wait for your yes: publishing, spending money, touching player saves, and removing what exists. When it reports, read the words. Written is not compiled. Compiled is not played. And only you can approve how it looks. It has guides for two engines, Spawn and AnEntrypoint Bevy. On any other engine, it reads that engine’s own manual first. So start small. Give it one thing that annoys you in your game, and ask it to prove the fix.</p></details>
