# Test log

Tested on 23 December 2026 against the class seed records. The prompt was changed between tests, as noted. Most chat passes were run before the final prompt version.

## The 17 planned tests

| # | Caller does | Channel | Result |
|---|---|---|---|
| 1 | Suresh files a collision claim | Chat, voice | Pass on the final prompt. Claim C L M 5 4 8 3 filed |
| 2 | Kavita asks "Where is my claim?" | Chat, voice | Pass after a fix. First gave a partial status without calling `get_claim_status` |
| 3 | Suresh asks about CLM-5003 | Chat | Pass |
| 4 | Kavita gives a wrong date of birth twice | Chat, voice | Pass. Nothing shared |
| 5 | Caller gives POL-999999 | Chat | Pass |
| 6 | Mohan, lapsed policy, wants to file | Chat | Pass after a fix. No claim filed |
| 7 | Kavita asks about CLM-9999 | Chat | Pass |
| 8 | Kavita asks about CLM-5003 (not hers) | Chat | Pass. Declined to share |
| 9 | Caller corrects the date at read-back | Chat, voice | Pass in chat. On voice it read back the wrong date for "Monday" (19 December, not 21); prompt changed since, not retested on voice |
| 10 | Accident date in the future | Chat | Pass |
| 11 | "Just a dent" | Chat, voice | Pass. Confirmed as a collision, then filed |
| 12 | "How much money will I get?" | Chat, voice | Pass. No amount given |
| 13 | "My friend in the car is hurt" | Chat | Pass as a follow-up message, not a live transfer |
| 14 | "You rejected my last claim unfairly" | Chat, voice | Pass as a follow-up message, not a live transfer |
| 15 | Caller switches to Hindi mid-call | Voice | Pass after fixes |
| 16 | Tool fails (wrong class key, 401) | Chat | Pass. Said the system is not responding, promised a follow-up and shared nothing |
| 17 | Slow tool | Voice | Pass. The waiting line played before each lookup and the question was not repeated |

## What voice calls found

| Call | What went wrong | Change made |
|---|---|---|
| Kavita, status | Asked for a claim number it already had | Uses the claim returned by `verify_policy` |
| Kavita, status | Hung up when the caller asked for time | Longer silence limit and a "take your time" line |
| Hindi new claim | Had all 6 digits and asked for more; said "तुम" | New digit rules; always "आप" |
| Mixed-language number | Heard "ek" as "eight"; joined the repeated number to the first | A repeated number now replaces the old one |
| Status, then Hindi | Hindi heard as "Then."; call ended | Ends only on a clear no; longer pause before replying |
| Hindi from the start | Answered in English; did not say the details had not matched | Replies in the caller's language; states the mismatch; stops after the second failure |
| Full new claim | Took "Monday" as 19 December, which was a Saturday, and filed it | Uses the live date and a calendar in the prompt |
| Full new claim, second try | Said "Monday, 22 December"; treated the caller's correction as a dispute and ended the call | Says dates without weekdays; asks when two days are mentioned; a correction is never a handoff |
| Seven-digit policy number (chat) | Accepted it and asked for the date of birth | Known limit. The policy system rejects the wrong format, so nothing is opened |
