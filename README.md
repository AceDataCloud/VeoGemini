# Veo by Ace Data Cloud for Gemini CLI

New installations use `gemini extensions install https://github.com/AceDataCloud/VeoMCP`. On an existing installation, run `gemini extensions update veo-by-ace-data-cloud`, accept the migration release and check for updates again to switch sources. The extension and credential setting names are preserved. For installations pinned to an old tag, install from the new repository URL.

![Veo](assets/icon.png)

Create a Veo video from text or reference frames, then retrieve the original task. Ace Data Cloud maintains this independent integration for Gemini CLI.

[简体中文](readme/README_zh_Hans.md) · [API Keys](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=veo-gemini) · [Current pricing](https://platform.acedata.cloud/models?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=veo-gemini)

## Install and configure

From the source checkout, run `gemini extensions install .`. After a tagged asset is published, install it with `gemini extensions install https://github.com/AceDataCloud/VeoGemini`. The official Gallery discovers eligible public repositories through the `gemini-cli-extension` topic.

Sign in to Ace Data Cloud and create or copy an API Key in [Applications](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=veo-gemini). Allow the intended service endpoints `/veo/videos`, `/veo/tasks` and check the available balance. During installation, paste the raw Key into **Ace Data Cloud Veo API Token**. To update it, run `gemini extensions config veo-by-ace-data-cloud "Ace Data Cloud Veo API Token"`.

## Use the extension

Run `gemini extensions list` to confirm installation and `gemini mcp list` to check the connection. In Gemini CLI, `/veo-check` reads the service reference without generation or search. If your main Gemini model charges per request, starting a prompt may incur model usage.

Use `/veo-task ORIGINAL_TASK_ID` to retrieve an existing task.

Choose text or image generation from the current tool schema. Veo image-to-video accepts an ordered `image_urls` array. Use the first and last image in their intended order where the selected model supports it. Check the current model, aspect ratio, and resolution before calling the tool.

## Tools and source

`veo_list_models`, `veo_get_prompt_guide`, `veo_text_to_video`, `veo_image_to_video`, `veo_get_task`, `veo_get_tasks_batch`

The hosted MCP contract lives in [VeoMCP](https://github.com/AceDataCloud/VeoMCP/tree/b4d5064682ef2686df390f477185ccc146b9b2aa). The product illustration comes from the [published product artwork](https://storage.googleapis.com/gdm-deepmind-com-prod-public/media/original_images/nav__dm__veo__large.svg).
