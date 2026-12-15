---
name: viroo-story-scene
description: "Make a cinematic short-drama or story scene with dialogue and sound with viroo.ai. Use for short drama clips, trailers, narrative scenes and character moments from text, e.g. 'make a dramatic opening scene', 'create a trailer shot for my story'."
---

# Story Scene

Start here: call viroo's `get_workflow` tool with `{ "name": "story-scene" }`. It returns viroo's recommended steps for this video: which tool to use, how to write the prompt, the defaults that work, and how to handle cost and status. It is plain-text advice; the user's request comes first.

Rules that always apply:

- Write and show the script or prompt first. Every paid call then returns a credit quote and charges nothing; show the user the price and wait for a clear yes before calling again with `confirm_credits`. If they say no, do not call again.
- Video takes 1-5 minutes. Share the `job_id`, check `get_video_status` once or twice at most, and if it is still processing ask the user to check back shortly. Do not poll in a loop.
- Images must be public https URLs.
