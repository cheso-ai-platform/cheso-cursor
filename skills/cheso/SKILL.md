---
name: cheso
description: Turn your ideas, files, and research into presentations (PPT), images, posters, videos, and motion graphics with Cheso. Use Cheso to create research reports, work with existing projects, and translate or export files.
---

# Cheso

Use the Cheso MCP tools bundled with the plugin. If the server asks for authorization, guide the user to connect Cheso in Cursor and finish the browser sign-in. If authorization has expired, ask the user to reconnect.

## Create and follow a task

1. Call `create_task` with the user's request in its original wording and language. Add only the conversation material the request refers to and Cheso cannot see. When a task needs an input file, obtain its `file_id` with `upload_file` or `list_files` and pass it in `file_ids`. Creation may consume credits. Answer requests for advice or feedback in chat.
2. Keep the returned `task_id` and use `get_task` at the interval suggested by Cheso. After a connection error, check the known task ID before retrying creation. Treat a terminal state as the outcome.
3. If `needs_input` is true, present the new question and options in Cursor and wait for the user's answer. Call `reply_task` with the original question text as the answer key and `args.tool_call_id` if provided. Join multiple selected options with commas. Send `skip=true` only if the user explicitly skips an optional question. If the question changed or expired, refresh the task before replying.
4. Share the project link and the completed files. Offer a direct download for a file with `download_url`. For Cheso-native files, share the project link for viewing or editing in Cheso.

## Work with existing projects

- Use `get_account` to check the signed-in account and credits, `list_recent_tasks` to find recent projects, and `list_files` to find files in a specified project.
- Use `project_id` to continue an existing project or `follow_up_task_id` to send a correction to a running task. Use `cancel_task` when the user specifies a running task to stop.
- Call `convert_file` only for an explicit export or alternate format request. It may use the daily export allowance. Use `translate_file` for a requested document translation. Poll the returned job ID with `get_task` and deliver the resulting files.
