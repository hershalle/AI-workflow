# Estimation Guide

Give the lean, realistic number first. The user should not have to remove padding one question at a time.

## Before estimating

- The default is one story, one task. Ask the user whether the story should be split into several tasks, and suggest a split when one makes sense.

## Scope

- An estimate covers task writing, developer design, development, PR, QA test writing and QA. Leave out App Review, release and time spent waiting on other people unless the user asks for them.
- QA usually runs alongside the PR. Confirm that with the user for each estimate instead of assuming it.
- Work that has its own ticket is a prerequisite. Name it and leave it out of the number.
- Assume App Store Connect is already set up, for example the products and offers a paywall sells. Leave its setup out of the number.
- A task that already has a PR open in GitHub counts as done. Assume it is merged to main before the feature starts and leave it out of the number. List those PRs in the estimate so the reader remembers the assumption.

## Pricing

- Assume development is done with AI unless the user says otherwise. Price the change as one piece at that pace: the AI writes the code and tests, the user reads the diff, and there is one round of corrections. Do not split the change into rows and round each row up.
- Every part of the development number needs a reason found in the code. Do not add work or a risk buffer without evidence for it. The fixed additions below are the only exceptions.
- Verification before the PR means the developer running the change. Ask the user whether minimal verification is enough, because QA runs the same scenarios again. Show the number for both options.
- For purchase work this is already decided: the purchase scenarios go to QA. That covers cancelled and failed purchases, a purchase interrupted before it is granted, Ask to Buy, refunds, reinstall and a second device. The developer keeps one successful purchase with the local StoreKit file and the automated tests. Price purchase work at minimal verification and say which scenarios QA takes.

## Fixed additions

Add these on top of the development number:

- Task writing: the time to turn a product story into a Task. Count at least 1 day for a big story, because stories usually arrive incomplete and need clarifying.
- Developer design: count at least 1 day for a big story.
- QA test writing: pad this part, because it usually takes longer than planned.

## Working days and calendar time

- Give the estimate in both working days and calendar time.
- When converting working days to calendar time, add 1 holiday day per month for each worker.
- When the dates the work is scheduled for are known, flag any holidays or workers' days off that fall inside them.

## Open questions

- Raise questions and cases the user may not have thought about, but only the ones whose answer can change the number. The user wants these alerts.
- Leave out a question or a difference that costs about the same either way. Do not list it in a separate section either.
- List them apart from the number, with no time attached. Add time for one only after the user answers it.
