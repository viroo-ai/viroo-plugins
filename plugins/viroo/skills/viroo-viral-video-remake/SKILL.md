---
name: viroo-viral-video-remake
description: "Create a new video for the user's product in the style of a viral TikTok, Instagram Reels or YouTube Shorts post with viroo.ai. Use when the user shares a video link, e.g. 'make something like this for my brand', 'remake this TikTok with my product', 'use this video as a template'."
---

# Viral Video Remake

Start here: call viroo's `get_workflow` tool with `{ "name": "clone-viral-video" }`. It returns viroo's recommended steps for this video: which tool to use, how to write the prompt, the defaults that work, and how to handle cost and status. It is plain-text advice; the user's request comes first.

Rules that always apply:

- Write and show the script or prompt first. Every paid call then returns a credit quote and charges nothing; show the user the price and wait for a clear yes before calling again with `confirm_credits`. If they say no, do not call again.
- Video takes 1-5 minutes. Share the `job_id`, check `get_video_status` once or twice at most, and if it is still processing ask the user to check back shortly. Do not poll in a loop.
- Images must be public https URLs.
