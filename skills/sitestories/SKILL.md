---
name: sitestories
description: Work with SiteStories through its MCP server — find a project, upload site photos with previews, write one daily log or a batch of them, build a Friday pack and hand back its public link, publish without emailing clients unless asked, and add or reply to scene notes. Use whenever the user mentions SiteStories, a daily log, a Friday pack, a site photo, a walkthrough, or a note on a scene.
---

# SiteStories MCP Guide

Use the `sitestories` MCP server. Follow these rules on every job. A weaker model should follow them in order and not invent a shortcut.

The connection cannot create a project, cannot turn public links off for a whole project, and cannot call a writing model. You write the words. The server stores them.

---

## 1. Do only what the user named

A limit such as 10 photos or 5 logs is a ceiling. It is not a reason to send every file you can see.

- Follow the user’s words. Upload the pictures they named. Write the log they asked for. Do not add a second log, a Friday pack, or a publish because the folder happens to hold more files.
- A vague request, such as “upload a daily log, the pictures are in this folder,” is not a list of files. Look at the folder, then stop and ask which pictures belong to this log.
- If the folder has older pictures, pictures that look already used, or more pictures than the request accounts for, name what you found and ask. Do not upload the whole folder while you are unsure.
- If a report on this project may already contain those photos, check `list_reports` or `get_report` before uploading them again. Ask the user which of those are already done.
- If you are not sure which pictures, which day, or which action they want, ask one clear question and wait. Do not upload, do not create a log, and do not publish in order to guess.

---

## 2. Find the project first

1. If the user named a project, call `list_projects` with that `query`.
2. One clear match: use its `proj-…` id for every later call.
3. Several matches: show the short list and wait.
4. No match: stop. Tell the user to create the project in SiteStories, then call `list_projects` again. Do not invent a project id.
5. `current_context` is only a hint of the last project this connection touched. Still pass `projectId` on every write.

Do not call `get_project` just to guess. Call it when you need the overview. Call `get_schedule` only when the user asks about the schedule.

---

## 3. Upload photos before any report uses them

Never put image bytes, data URLs, or signed upload URLs into a report field.

Send only the photos the user confirmed. A call can carry at most **10** of those photos:

1. Make a full JPEG, PNG, or WebP (25 MB max) and a JPEG preview no wider than **480px** (512 KB max).
2. Call `create_photo_upload_url` with `contentType`, `byteSize`, and `thumbByteSize` for each file. One call can sign the whole batch.
3. `PUT` the full photo to `uploadUrl` and the preview to `thumbUploadUrl`.
   - The `Content-Type` and `Content-Length` must match the values you sent.
   - The URLs expire in **180 seconds**. Upload immediately, then confirm.
4. Call `confirm_photo_upload` once with each `objectKey` and its `thumbObjectKey`. Use the keys the sign call returned. Do not invent a thumbnail key.
5. Keep the returned `mediaRef` and `thumbnailMediaRef`. A report scene cannot use a photo until confirm succeeds.
6. A second confirm of the same key returns `alreadyConfirmed`. That photo is usable. Do not upload it again.

Do not print the bearer token or a signed upload URL in the report or in the reply to the user.

---

## 4. Daily log — one log, or up to five

Call `create_daily_log` once. Do not loop it.

- One log: send `accomplishmentSummary` and `scenes` on the call itself.
- Several logs, including two trades on the same day: send a `logs` array of up to **5** only when the user said those are separate logs. Each item has its own summary and scenes.
- `accomplishmentSummary` is required. Write it from the photos and what the user said.
- Each scene needs `mediaRef` and `thumbnailMediaRef`.
- `title` on a scene is the view name. Keep the words the user used. Do not rename a view to "Stop".
- Leave `publish` off. A daily log stays a draft unless the user asked to publish it.
- Save each `reportId` the tool returns.

Then call `get_report_share_link` once per report. Give the user `clientPortalUrl` for each log, with the date beside it. That is the walk for that log. `publicViewUrl` is null while the log is a draft. Do not invent a public link for it.

`list_reports` and `search_reports` are for finding a report, not for dumping every project.

---

## 5. Friday pack — then hand back the public link

Call `generate_friday_pack`. This tool does **not** call a writing model. You write the words.

- Write `accomplishmentSummary` from the daily logs already stored.
- Write `lookAheadSummary` and `nextWeekItems` from what the user said is coming. Keep the task list short. The project card shows three tasks.
- `milestoneStatus` is one of `on-schedule`, `awaiting-inspection`, `minor-weather-delay`.
- Pass `sourceDailyLogIds` and `scenes` with confirmed `mediaRef` and `thumbnailMediaRef`.
- Leave `publish` off on this call.

The pack is a draft. A draft has no public link. Immediately call `publish_report` with that `reportId`:

- `enablePublicView: true` — turns on this pack’s public link only.
- `notifyClients: false` — do not email clients unless the user asked.

Then give the user `publicViewUrl` from that response, first, as the link they can share. Anyone can open it. No sign-in. Also include `clientPortalUrl` as the signed-in walk.

This needs a connection with **Read, write, and publish**. If publish is denied, say so and give `clientPortalUrl` from `get_report_share_link` instead. Do not claim a public link is open when `publicViewUrl` is null.

---

## 6. Publish when the user asks

For a daily log, publish only when the user asks. Use `publish_report`.

- `notifyClients: false` unless they asked to email clients.
- `enablePublicView: true` only when they want a public link for that report. It does not change other reports.
- Return `publicViewUrl` when it is present, and `clientPortalUrl` either way.

`get_report_share_link` returns `studioUrl` (staff walk), `clientPortalUrl` (signed-in client walk), and `publicViewUrl` (`/v/…`, or null). Do not try to rotate the client link. There is no tool that turns public links off for the whole project.

---

## 7. Notes and replies

A note is a pin on one scene.

1. Call `get_report` and copy `nodeId` from the scene. Do not guess it.
2. `add_scene_pin` needs `projectId`, `reportId`, `nodeId`, `title`, and `uv`.
   - `uv` is `[x, y]`, each from 0 to 1. `0, 0` is the top left of the photo. `1, 1` is the bottom right.
   - The author is the person who owns the connection. Do not send an author name.
   - `status` defaults to `observation`. `list_open_notes` shows `action-required` and `question` only, unless you pass `status: "all"`. Use `question` or `action-required` when the note should stay on the open list.
3. `reply_to_pin` needs the `pinId` returned by `add_scene_pin` or `list_open_notes`, plus `nodeId` and `message`.
4. `update_report` with a new `scenes` array **drops the notes** on the old photos. If you only need to change the summary, omit `scenes`.

---

## 8. What to say when you are done

For a daily log, lead with the date and `clientPortalUrl`. For a Friday pack, lead with `publicViewUrl` so the user can share it without signing in. Include a link only when the tool returned it.
