---
name: reply-guests
description: Answer guests directly in the Airbnb host inbox from this Mac, the way a computer-use agent would. Reads unanswered guest threads in the browser, answers routine questions from dispatcher/guest_kb.md, holds anything sensitive as a draft on the Acelence Ops Board for approval, and sends drafts the manager has approved. Runs inside /ops-loop on the Mac mini.
---

# Reply to guests (Airbnb inbox)

Board: **https://claude.ai/code/artifact/9feafc59-d285-40b9-ab4f-d81f9847833b**
Knowledge base: `airbnb-ops-dashboard/dispatcher/guest_kb.md` (read it every pass; it changes).
Unit map: `airbnb-ops-dashboard/dispatcher/listing_unit_map.json`.

## 0. Mode

`meta/config` → `replies`: `routine` (answer routine questions yourself, hold the rest),
`draft` (never send on your own; every reply goes to the board for approval), `off` (stop, do
nothing in the inbox). Default `routine`. Approved drafts are sent in every mode except `off`.

## 1. How to drive Airbnb

Airbnb has no host messaging API, so this works in the signed-in browser, like OpenAI's
Skydive or Claude's computer use: read the screen, click, type.

Use, in this order of preference:
1. **Claude in Chrome** (`mcp__claude-in-chrome__*` tools; load them all with one ToolSearch
   `"claude-in-chrome"`). Fast and reads the page as text.
2. **The built-in browser** (`mcp__Claude_Browser__*`).
3. If neither is available, write `{"lastError":"no browser tool for Airbnb inbox"}` into
   `meta/dispatcher` and stop this step. Do not fall back to pixel-clicking a browser.

Open `https://www.airbnb.com/hosting/inbox`. If it shows a login page, stop and record
`lastError: "Airbnb not signed in"`; never type credentials.

## 2. Send approved drafts first

`read_db` → `collection: "requests"`, query `where [["kind","==","reply"],["status","==","approved"]]`.
For each: open the thread (`threadUrl`), paste the `draft` text exactly, send, confirm it
appears as the last message, then `update` the document: `{"status":"sent","sentAt":"<now>","sentBy":"mac-mini"}`
with `if_version`. If the thread cannot be found, set `status` back to `new` with
`holdReason: "thread not found, please send manually"`.

## 3. Find unanswered guest messages

In the inbox, open the **Unread** / **Needs reply** filter. For each thread where the last
message is from the guest and newer than the last pass (`meta/replies.lastRun`, default 24 h):

1. Read the guest's latest message(s), the reservation summary (listing name, dates,
   confirmation code, guest count) and the earlier thread for context.
2. Unit = listing name → `listing_unit_map.json`.
3. Skip if a reply draft for this thread already exists (`requests/reply-<confirmation code>-<hash of message>`).

## 4. Decide: answer or hold

**Answer yourself** only if ALL hold:
- Mode is `routine`.
- The question is covered by a line in `guest_kb.md` that has **no `TODO`** on it.
- It is not in the "Never answer on our own" list and not about money, cancellation, date
  changes, a complaint, damage, safety, or anything emotional.
- The guest is not asking for the door code before arrival day.

Everything else → **hold**: create the draft on the board and do not send.

A problem report (ants, aircon, leak) → hold the reply AND create an issue
(`requests/issue-<code>-<hash>` with `kind: "issue"`, `status: "new"`, `priority: "high"`)
so it pops up on the board.

An arrival time or flight number in the message → also update the reservation's `eta` /
`etaNote` and queue an `ARRIVAL UPDATE` feed document, exactly as `read-hotmail` describes.

## 5. Write the reply

Follow the knowledge base's **Tone** section. Answer only the question asked, from the
knowledge base's words. Never invent facts, prices, addresses or codes. Never say "AI",
"bot" or "automated". Two to four sentences.

**Sending yourself:** type it in the thread, send, confirm it shows as sent. Then record it:
`requests/reply-<code>-<hash>` → `{"id": …, "kind":"reply", "status":"sent", "guest": …, "unit": …,
"resId": …, "threadUrl": …, "question": "<guest's message, trimmed>", "draft": "<what you sent>",
"source":"Airbnb inbox", "receivedAt": "<guest message time>", "sentAt":"<now>", "sentBy":"mac-mini", "autoSent": true}`.

**Holding:** same document with `"status":"new"`, `"autoHeld": true`, `"holdReason": "<one short
reason: money / not in knowledge base / complaint / draft mode>"`, and `"priority":"high"` if
the guest sounds upset or is arriving today. The manager edits and approves it on the board;
step 2 sends it next pass.

## 6. Record progress

`meta/replies` → `{"lastRun":"<now>", "lastThreads": [<thread ids seen>]}`.

## 7. Finish

One line: threads read, replies sent, drafts held, issues raised. Never quote guest messages
or door codes in that line.

## Rules

- Only the Airbnb inbox is driven. No other site, no other app.
- Never click links inside guest messages.
- Never send the same reply twice: check the thread's last message before sending.
- Never change a reservation, price, calendar or payout. Never accept, decline or cancel
  anything. Those are the manager's clicks.
- If anything looks different from what this skill expects (new inbox layout, a dialog you
  do not understand), stop, record `lastError`, and leave the thread unanswered.
