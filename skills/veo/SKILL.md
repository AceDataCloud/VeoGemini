---
name: veo
description: "Create a Veo video from text or reference frames, then retrieve the original task."
---

# Veo by Ace Data Cloud

Use `veo_list_models` to inspect reference data. Choose text or image generation from the current tool schema. Veo image-to-video accepts an ordered `image_urls` array. Use the first and last image in their intended order where the selected model supports it. Check the current model, aspect ratio, and resolution before calling the tool.

Before a request that spends service credits, use the user's existing authorization and review current price. Use the native sensitive setting `Ace Data Cloud Veo API Token` for API Keys and keep credentials out of prompts and logs.

After submitting an authorized generation, retain the original task ID and use `veo_get_task` with `task_id` to retrieve it. Report pending, successful, or failed states as returned. A timeout does not establish a failed submission. Report actual media URLs when the terminal result supplies them. A second generation is a separate action.
