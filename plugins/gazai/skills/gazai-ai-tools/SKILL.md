---
name: gazai-ai-tools
description: Browse and run GAZAI AI tools, or turn a prompt into a private AI tool, test it, adjust its price and publish it with approval.
---

# GAZAI AI tools

1. Use `list_ai_tools` and `get_ai_tool` for public tools. Read the input schema and price before proposing a run. For edits use `list_managed_ai_tools` and `get_ai_tool_config`. Keep workflows and system instructions private. If management is unavailable, the account needs write-aiTools and the app needs ai-tools:manage.
2. For a new tool, agree on the output, model, input fields, prompt, cover, translations and token price. Call `create_ai_tool` or copy a managed tool with `duplicate_ai_tool`. Both start private. Read back the saved configuration.
3. Use `update_ai_tool` with the current revision as expectedRevision and only the intended changes. Send complete arrays and workflows when replacing them. On a conflict, read again and reconcile the edits with the user.
4. Explain the estimated cost before running. Test runs spend tokens and count against the app’s daily allowance. Once authorized, use `test_run_ai_tool` for drafts or `run_ai_tool` for public tools. Use one new UUID per order and reuse it on retries. Poll `get_ai_tool_result` with that requestKey and include test=true for a test. Show the result before publishing.
5. Use `set_ai_tool_price` for pricing. Confirm the tool name, price and audience with the user before publishing. Only after explicit approval call `set_ai_tool_visibility` with visibility=public and confirmPublic=true. Read back the visibility and price. Leave the draft private if approval is missing.
