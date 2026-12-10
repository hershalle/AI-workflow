# Estimation Guide

Give the lean, realistic number first. The user should not have to remove padding one question at a time.

## Scope

- An estimate covers development, PR and QA. Leave out App Review, release and time spent waiting on other people unless the user asks for them.
- QA usually runs alongside the PR. Confirm that with the user for each estimate instead of assuming it.
- Work that has its own ticket is a prerequisite. Name it and leave it out of the number.

## Pricing

- Assume development is done with AI unless the user says otherwise. Price the change as one piece at that pace: the AI writes the code and tests, the user reads the diff, and there is one round of corrections. Do not split the change into rows and round each row up.
- Every part of the number needs a reason found in the code. Do not add work or a risk buffer without evidence for it.
- Verification before the PR means the developer running the change. Ask the user whether minimal verification is enough, because QA runs the same scenarios again. Show the number for both options.
- For purchase work this is already decided: the purchase scenarios go to QA. That covers cancelled and failed purchases, a purchase interrupted before it is granted, Ask to Buy, refunds, reinstall and a second device. The developer keeps one successful purchase with the local StoreKit file and the automated tests. Price purchase work at minimal verification and say which scenarios QA takes.

## Open questions

- Raise questions and cases the user may not have thought about. The user wants these alerts.
- List them apart from the number, with no time attached. Add time for one only after the user answers it.
