---
name: viroo-ugc-ad
description: "Make a creator-style UGC video ad for a product with viroo.ai. Use when the user wants a testimonial, unboxing, problem-solution, AI spokesperson or talking-to-camera ad for TikTok, Reels, Meta or Shorts, e.g. 'make a UGC ad for my serum', 'turn my product photo into an ad', 'I need a TikTok ad with someone talking about my product'."
---

# UGC Ad

Start here: call viroo's `get_workflow` tool with `{ "name": "ugc-ad" }`. It returns viroo's recommended steps for this video: which tool to use, how to write the prompt, the defaults that work, and how to handle cost and status. It is plain-text advice; the user's request comes first.

Rules that always apply:

- Write and show the script or prompt first. Every paid call then returns a credit quote and charges nothing; show the user the price and wait for a clear yes before calling again with `confirm_credits`. If they say no, do not call again.
- Video takes 1-5 minutes. Share the `job_id`, check `get_video_status` once or twice at most, and if it is still processing ask the user to check back shortly. Do not poll in a loop.
- Images must be public https URLs.
