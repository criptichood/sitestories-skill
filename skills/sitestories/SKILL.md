---
name: sitestories
description: Work with SiteStories through its MCP server — find a project, upload site photos with previews, write one daily log or a batch of them, build a Friday pack and hand back its public link, answer a question about this week’s log including its notes, read or update the project schedule when asked, delete a task it added in the last hour, publish without emailing clients unless asked, and add or reply to scene notes. Use whenever the user mentions SiteStories, a daily log, a Friday pack, a site photo, a walkthrough, a schedule, or a note on a scene.
---

# SiteStories MCP Guide

Use the `sitestories` MCP server. Follow these rules on every job. A weaker model should follow them in order and not invent a shortcut.

The connection cannot create a project, cannot turn public links off for a whole project, and cannot call a writing model. You write the words. The server stores them. A schedule change still needs the person to ask for that change.

---

## 1. Do only what the user named

A limit such as 10 photos or 5 logs is a ceiling. It is not a reason to send every file you can see.

- Follow the user’s words. Upload the pictures they named. Write the log they asked for. Do not add a second log or a Friday pack because the folder happens to hold more files.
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

`list_projects` returns **10** projects at a time. Pass `query` with the name they used. Do not walk `offset` unless they asked to see more projects.

Do not call `get_project` just to guess. Call it when you need the overview. Its `recentReports` list is this week only. Call `get_schedule` only when the user asks about the schedule, and follow section 9.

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
- A before-and-after scene puts the earlier photo in `mediaRef` and the later photo in `comparisonMediaRef`. The Before control shows `mediaRef`. The After control shows `comparisonMediaRef`. Omit `comparisonMediaRef` when the scene has one photo.
- `title` on a scene is the view name. Keep the words the user used. Do not rename a view to "Stop".
- Send `publish: true`. The user does not have to say “post” or “publish”. A log they asked you to create is published.
- Leave `publish` off only when they said to keep a draft, leave it for review, or not to publish.
- Tie the log to schedule tasks only by the rule in section 9.
- Save each `reportId` the tool returns.

Then call `publish_report` once per report, unless they asked for a draft. `publish: true` on create stores it as published, and the public link stays off until this call. Use `enablePublicView: true` and `notifyClients: false`. Do not email clients unless they asked. Give them `publicViewUrl` first, with the date beside it. Anyone can open it. Also include `clientPortalUrl`.

If this connection cannot publish, create the log with `publish` omitted and follow section 6. Do not claim it is published.

To see whether a log already exists, use the week window in the next section. Do not list the whole project.

---

## 5. Friday pack — then hand back the public link

Call `generate_friday_pack`. This tool does **not** call a writing model. You write the words.

- Write `accomplishmentSummary` from the daily logs already stored.
- Write `lookAheadSummary` and `nextWeekItems` from what the user said is coming. Keep the task list short. The project card shows three tasks. Do not fill this from hidden schedule lines. Section 9 says which schedule lines are safe to mention.
- `milestoneStatus` is one of `on-schedule`, `awaiting-inspection`, `minor-weather-delay`.
- Pass `sourceDailyLogIds` and `scenes` with confirmed `mediaRef` and `thumbnailMediaRef`.
- Leave `publish` off on this call, then publish it in the next step. If they said to keep this pack as a draft, stop after this call and follow section 6.

Unless they asked for a draft, call `publish_report` with that `reportId`:

- `enablePublicView: true` — turns on this pack’s public link only.
- `notifyClients: false` — do not email clients unless the user asked.

Then give the user `publicViewUrl` from that response, first, as the link they can share. Anyone can open it. No sign-in. Also include `clientPortalUrl` as the signed-in walk.

This needs a connection with **Read, write, and publish**. If publish is denied, say the pack is still a draft and give `clientPortalUrl` from `get_report_share_link`. Do not claim a public link is open when `publicViewUrl` is null.

---

## 6. Say whether it is published

A log they asked you to create is published. They do not have to say that word. Use `publish_report` as section 4 and section 5 describe.

- `notifyClients: false` unless they asked to email clients.
- `enablePublicView: true` turns on this report’s public link only. It does not change other reports.
- Return `publicViewUrl` when it is present, and `clientPortalUrl` either way.
- If they asked you not to include a link, still say the log is published.

Leave a log as a draft only when they said to keep a draft, leave it for review, or not to publish, or when this connection cannot publish. If the log is a draft, the reply must say **this is still a draft** before anything else. Say that even when you include no link. A missing link is not the same fact: they may have asked you to leave the link out, and a published log can be described without one.

A draft is not private to the person who created it. Every staff member of the company can open it on that project. A client on the project cannot see it. The public link does not open it. Say that when you tell them it is still a draft.

`get_report_share_link` returns `studioUrl` (staff walk), `clientPortalUrl` (signed-in client walk), and `publicViewUrl` (`/v/…`, or null). Do not try to rotate the client link. There is no tool that turns public links off for the whole project.

---

## 7. When the user asks about a log

Example: “Do we have a daily log today?”

1. Find the project, as in section 2.
2. Call `list_reports` with `packType: "daily-log"`. Leave `withinDays` unset. The server returns the last **7 days**, at most **8** reports. Do not raise `limit`. Do not walk `offset` to collect older logs.
3. If they asked about today, pick the log whose `dateLabel` is today. If this week has no log for today, say so. Do not search an older week.
4. Call `get_report` for that one log. Read `accomplishmentSummary`. Then read each scene’s notes: `title`, `status`, `description`, and `replies`.
5. Lead the answer with the date and the summary. If a note is `question` or `action-required`, include the note and any reply. Mention an `observation` in one line.
6. Only if the user said the work was last week, or about two weeks ago, call `list_reports` again with `withinDays` **14** or **21**. 21 is the maximum. If you are not sure which week they mean, ask. Do not widen the window to be thorough.

`search_reports` searches that same window inside one project. `projectId` is required. It does not search every project.

`list_open_notes` lists open questions for that same week, at most 12, and each one includes `replyCount` and `latestReply`. Pass `reportId` when you already have the log. For the summary of one log, `get_report` is the source of the notes and the replies.

---

## 8. Notes and replies

A note is a pin on one scene. The walk has four types. Send the value on the left. Say the name on the right. Do not invent another type, and do not call a note a client question.

- `question` — **Question.** Someone still needs to answer. That person may be a coworker, someone on the crew, or a client. Every question goes here, including one that is not for the client. Do not leave it off this type, and do not word the note as if the client must answer, unless the user said the client is the one who should answer.
- `action-required` — **Action Required.** Someone still needs to do the work.
- `observation` — **Site Observation.** A note that stays off the open list.
- `approved` — **Approved.** The note is closed.

`list_open_notes` returns Question and Action Required. Site Observation and Approved stay off that list unless you pass `status: "all"`.

The user does not have to point at a pixel.

When they say to leave a note, such as “the window is due next Wednesday because the shipment is late”:

1. They named the message. Do not study the photo for a defect, and do not invent a problem.
2. Call `get_report` and copy `nodeId` from the scene. Do not guess it.
3. If they named the photo or the view, use that scene. If the log has one photo, use it. If several photos and they did not say which, ask which photo.
4. If they did not point at a spot, send `uv` as `[0.5, 0.5]`, the middle of the photo. Tell them the note is on that photo and they can drag the pin in the walk.
5. Pick the type from the four above. A delay for the crew is `question` or `action-required`. It is still a Question or an Action Required when the client is not the audience.
6. The author is the person who owns the connection. Do not send an author name.

`uv` is `[x, y]`, each from 0 to 1. `0, 0` is the top left. `1, 1` is the bottom right.

`reply_to_pin` needs the `pinId` from `add_scene_pin`, `get_report`, or `list_open_notes`, plus `nodeId` and `message`.

`update_report` with a new `scenes` array **drops the notes** on the old photos. If you only need to change the summary, omit `scenes`.

---

## 9. Schedule — read it, and change it only when asked

Call `get_schedule` when the user asks what is scheduled, what is next, or which task a log belongs to. Pass the `proj-…` id.

The reply has `scheduleItems`, `currentScheduleItemId`, and `sharedWithClient`. `sharedWithClient` is whether signed-in clients can see this schedule. It stays false until `set_schedule_sharing` is turned on. Use `id`, `name`, `trade`, `startDate`, `endDate`, `status`, and `parentId` from that reply. `status` is `open`, `in-progress`, or `completed`. A task with a `parentId` belongs to that phase. You can read every task, including ones added on the schedule page. `agentCanDelete` is true only for a task this connection added less than an hour ago.

`save_schedule_item` adds or updates one task. Omit `id` to add one. Copy `id` and `parentId` from `get_schedule` when you update. When a task should change, update that task. Do not delete it and add a replacement. A new task stays hidden from clients unless you send `clientVisible: true`. Changing `status` does not show or hide the task.

`set_schedule_sharing` shows or hides the schedule for signed-in clients. Call it only when the person explicitly asked to show the schedule to clients, or to stop showing it. Do not call it because a task was completed.

Do not delete a project. Do not delete a log. Update the log that is already there.

`delete_schedule_item` deletes a task this connection added less than an hour ago. That task does not go to the recycle bin. Call it only when the person asked to remove that new task and an update would not do. If the tool refuses, stop. Tell them to remove it on the schedule page. Do not try a second delete, and do not say the task is gone. `list_schedule_recycle_bin` lists tasks a person removed on the site, and the day each one leaves the bin. `restore_schedule_item` puts one back. Any staff connection on the project can restore a task. There is no tool that empties the bin. Emptying the bin, and deleting one entry there, are final and happen in SiteStories.

Ask before you mark a task `completed`. If they still want a review or a last touch, leave the status as it is. Do not send `clientVisible: true` unless they said that line is ready for the client.

On `create_daily_log`, pass `scheduleItemIds` and `schedulePhaseLabel` only when the user said this log belongs to those tasks. Copy each id from `get_schedule`. Do not invent an id, and do not attach every open task.

Sharing stays with the contractor:

- There is no public schedule link. Do not invent one. Do not add the live schedule to `publicViewUrl`. That address is the photo walk only.
- A signed-in client sees the schedule in the walk sidebar only after `set_schedule_sharing` is on, and only the lines left visible. A hidden phase stays hidden, including its tasks. `get_schedule` shows `clientVisible` so you can tell which lines are held back.
- Completed is the contractor’s record. It does not by itself show that line to the client. Work can be finished and still held back for a review or a last touch. Leave those lines out of a client message unless the user said to include them.

When they ask what is next for the crew, answer from `open` and `in-progress` items, and name the current item when `currentScheduleItemId` matches. When they are writing for a client, use only what they said is ready to share.

---

## 10. What to say when you are done

If the log is a draft, the first sentence is that it is still a draft. Staff at the company can open it. Clients cannot, and there is no public link. Then give `clientPortalUrl` so they can open it while signed in.

For a published daily log or Friday pack, lead with the date and `publicViewUrl`. Also include `clientPortalUrl`. If they asked you not to include a link, still say it is published. Include a link only when the tool returned it.
