# Pull request format

## Number the title

Start the GitHub title with the emoji for the PR's position, then one space and a short title describing the change. For example, use `1️⃣ Classify upload failures` and `2️⃣ Retry temporary upload failures`. Put any repository title label after the emoji. Surface a conflicting enforced title rule in the stack plan.

A PR targeting the publication base is position one. Each child takes its parent's position plus one. Independent stacks restart at one, and a shared preparation PR keeps the same title wherever it appears. Use `🔟` for ten and a keycap per digit after that, such as `1️⃣1️⃣` for eleven.

## Write the body

Use the six emoji headings in the example below, in order. Write in plain English, like a teammate guiding a reviewer through this layer for the first time.

- **Stack** — list the numbered titles and base branches in review order. Mark the current row **This PR**. Use branch names while PR numbers are pending, then link each PR using its returned URL. A same-repository PR number also links on GitHub.
- **Summary** — lead with what changes for the user or caller. Trace one small example to its observable result. For a foundation layer, describe what its immediate consumer can now do.
- **Why this approach** — explain the decision a reviewer is most likely to ask about. Use first person when it helps explain a choice. Tie the reason to a concrete consequence, and explain unfamiliar terms where they matter.
- **Where to look** — give a numbered path through the actual files or symbols. Tell the reviewer what to notice at each stop.
- **How to verify** — give actionable checkboxes with an input or action and an expected result. Check a box only when that check ran and produced the stated result.
- **Stats** — finish with the two-column table below. Fold matching repository template fields into the body and place any additional required sections before Stats so the table is the last content.

## Measure this PR

For **Diff**, run `git diff --shortstat <parent-commit> <layer-commit>` using the two commits verified for this PR. Report files changed and lines added and removed. If binary files are involved, `git diff --numstat` over the same commits identifies the files without line counts.

For **Blast radius**, trace which screens, callers, jobs, or consumers can observe the change. Name them and give a count when the evidence supports it. If reach is only partly known, describe the confirmed scope and its limit.

Add other emoji-labeled rows when they tell the reviewer something specific about this layer, such as the request limit in a retry change or the tables touched by a migration. Take values from the diff, configuration, or completed checks.

## Worked example

The title is `2️⃣ Retry temporary upload failures`. The PR numbers and counts are illustrative.

```markdown
### 🥞 Stack

| PR | Change | Base |
| --- | --- | --- |
| #81 | 1️⃣ Classify upload failures | `main` |
| **#82 · This PR** | 2️⃣ Retry temporary upload failures | `uploads/errors` |
| #83 | 3️⃣ Show retry status in the photo picker | `uploads/retries` |

### 📝 Summary

If you tap Upload and the connection drops, the app now gives your photo up to two more tries. When the next attempt succeeds, your photo appears once, and you only had to tap once.

### 💡 Why this approach

Sometimes the server saves the photo, but its reply never reaches the phone. From the phone's side, that looks like a failed upload. I kept the same upload ID across attempts so the server can recognize the retry and return the photo it already saved.

### 🔍 Where to look

1. Start with `UploadClient.send`. It creates the upload ID **before** the retry loop. That placement is what keeps a lost reply from turning into a duplicate photo.
2. Then look at `shouldRetry`. It uses the error categories from #81 to give timeouts and `503` responses another try. A `403` means permission was denied, so the app shows that error right away.

### ✅ How to verify

- [ ] Let the server save a photo, then drop its first reply. Expect two requests with the same upload ID and **one saved photo**.
- [ ] Return `503` on every attempt. Expect the app to stop after the third request and show the upload error.
- [ ] Return `403` on the first attempt. Expect one request and an immediate permission error.

### 📊 Stats

| Metric | This PR |
| --- | --- |
| 📏 Diff | 2 files changed · `+34` / `−6` lines against #81 |
| 💥 Blast radius | 2 entry points share this code — camera uploads and photo picker uploads |
| 🔁 Request limit | 1 initial request + up to 2 retries per photo |
```
