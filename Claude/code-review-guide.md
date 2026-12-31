# Code Review Guide

- Before starting a review, ask which reader to write for, unless the request already says. With no one to ask, write for a reader who does not know the code.
  - **Knows the code:** skip `What the PR solves`. For each issue, say what goes wrong and how a user gets there.
  - **Does not know the code:** start with a `What the PR solves` section before `Issues`: the ticket number and title, the problem as the app's user sees it, and what the PR changes to solve it. For each issue, say what the code is for before what goes wrong and how a user gets there.
- When reviewing a branch, present each issue with both the problematic code and the suggested solution as code blocks, so the diff is immediately visible.
- For each issue, include the file name, the enclosing function or property name, and the line number(s).
- Format the issue header as a numbered list with the enclosing type and symbol, followed by the line number, then the issue description. Do not include the file path or a markdown link.
- Explain each issue before the code blocks.
- Split the review into `What the PR solves` when the reader does not know the code, a required `Issues` section for defects that can reach an app user, plus optional follow-up sections. Never list a follow-up finding as a code issue:
  - `Debug and Preview Issues` for defects whose effect is limited to previews, mock data, test views and debug views. Sort by who sees the effect, not by which file holds the code: a fault in production code that only a debug view shows goes here, with one sentence on why app users are not affected. Write each entry like an `Issues` entry, with the explanation and both code blocks. The header points at the symbol the issue is in, which may be a preview or debug type.
  - `Missing Tests` for behavior that is not covered.
  - `Missing Localization` for user-facing text that bypasses the project localization mechanism. Use the platform guide to distinguish localized literals from unlocalized strings.
- Follow-up sections are suggestions, not blockers. Mark each one `(optional)` in its header, and omit a section entirely when it would be empty.
- Entries in every section use the same header format, pointing at the production symbol.
- Number entries continuously across the whole review and never restart in a new section: when `Issues` ends at 2, the next section starts at 3. A number then names exactly one entry.
- An issue the branch did not cause still goes under `Issues`, or under `Debug and Preview Issues` when only those views show it, with `[Not from this branch]` at the start of its header. Before listing it, confirm it exists on the base branch and search the issue tracker. Add a `Ticket:` line (the link, or "none found") and a `Checked by:` line (ran it, or read the code only). Do not fix it, open a ticket or post it unless asked.
- When asked to check the PR's comments, add a `PR Comments` section after the issues. List only comments that were not applied, or were applied differently: what was asked, what was done, and what behaves differently.
- Output only the review sections. Do not report the PR's state (review status, CI, base branch, description).
- Don’t ask for a test just because a function was added. Explain what could go wrong that the test would catch.

## A finished review entry

The following is an illustrative review of a scheduler whose documented rule requires both notification permission and an enabled feature flag. The filename and line number are examples.

### Issues

1. NotificationScheduler.shouldSchedule:132: Notifications are scheduled when the feature is disabled

   File: `NotificationScheduler.swift`, property `shouldSchedule`, line 132.

   The scheduler decides whether to send a reminder notification. It should send one only when the user allowed notifications and the reminders feature is turned on. The code uses `||`, so one of the two is enough. A user who turned the feature off still gets reminders, as long as notifications are allowed.

   Current:
   ```swift
   var shouldSchedule: Bool {
       isAuthorized || isEnabled
   }
   ```

   Suggested:
   ```swift
   var shouldSchedule: Bool {
       isAuthorized && isEnabled
   }
   ```

2. [Not from this branch] NotificationScheduler.cancelAll():88: Cancelling reminders also removes notifications from other features

   File: `NotificationScheduler.swift`, function `cancelAll()`, line 88.

   Ticket: none found

   Checked by: read the code only

   Turning reminders off calls this function to remove the reminders that are still waiting. It removes every waiting notification in the app, so the user also loses notifications from other features. The base branch has the same code.

   Current:
   ```swift
   func cancelAll() {
       center.removeAllPendingNotificationRequests()
   }
   ```

   Suggested:
   ```swift
   func cancelAll() {
       center.removePendingNotificationRequests(withIdentifiers: reminderIdentifiers)
   }
   ```

If the implementation were already correct but lacked a test for disabling the feature, that would belong under `Missing Tests (optional)` instead. If the wrong condition sat in a preview's mock setup, where no app user can reach it, that would belong under `Debug and Preview Issues (optional)`.
