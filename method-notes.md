# Method notes

## Pipeline

1. **Board list.** One row per company: name, job board platform, board slug, and a sample of current titles used to confirm the slug belongs to that company.
2. **Collect.** Read each board's structured feed in full. Record HTTP status per board.
3. **Store.** Keep every open role with first-seen and last-seen dates. A role that stops appearing is closed on that run.
4. **Classify.** Map titles to role families with keywords, then remove matches on an exclusion list.
5. **Compare.** Count open roles per company and family, and the change since the last run and the previous day.
6. **Research.** Each night, refresh the 15 oldest company profiles (funding, leaders, recent publications) from sourced pages only.
7. **Report.** One morning post: totals, change, largest moves, new roles in tracked families, failed feeds.

## Counting rules

- **Read feeds, not pages.** Fetching a careers page through a summarizer truncated large feeds at about 40,000 characters, so the biggest labs were undercounted. Every count comes from a structured feed read in full.
- **Count distinct listings and topic matches separately.** One day held 131 distinct listings and 170 listing-to-topic matches. Reporting the larger number makes hiring look bigger than it is.
- **Label coverage changes as coverage, not growth.** Adding boards raises the total. Report "boards read" next to every total so a reader can tell the difference.
- **Use an absolute count as well as a share.** A share-of-roles rule made one large lab look absent from model training work, because training was a small share of a large total. Judge focus on both.
- **Keep failed feeds out of the change.** When a feed fails, carry the previous count, say so in the post, and count the days it has been failing.

## Lessons from building and running it

| Area | What happened | Do next time |
|---|---|---|
| Access | The cloud workspace could not reach the job feeds until three hosts were allowlisted. A browser workaround cost hours | Ask for network allowlisting before building any pipeline that depends on outside data |
| Collection | A slug probe across three job board platforms found 143 of 172 boards in two passes. Five names matched the wrong company | Probe by slug first, then check sample titles to confirm the company |
| Collection | Once allowlisted, 146 feeds ran in 26 seconds from the cloud and matched the browser baseline | Prefer a cloud script over browser automation for anything scheduled |
| Collection | A 404 means a wrong board name. A network block shows as no status with a proxy 403 | Test with three known-good boards before blaming the network |
| Collection | Two boards returned 404 for 12 days after the companies moved platforms, and fallback URLs also failed | Re-probe the slug on every platform after three days of 404 |
| Collection | A rate limit (HTTP 429) hit 19 feeds on one morning | Space requests per platform and retry 429s once after a pause |
| Classification | Title keywords put recruiters, accountants and legal engineers into strategy or deployment | Keep an exclusion list beside every keyword list and review the top of each family by eye |
| Research | Funding and leadership go stale fast | Fill profile facts only from a sourced nightly pass. Show "queued" until then, never fill from memory |
| Research | Many news pages could not be fetched, only seen in search results | Mark those facts "not verified" in the post instead of dropping or trusting them |
| Discovery | A popular jobs aggregator had no feed and showed the same 15 companies on every load | Use aggregators to discover companies, then track each company through its own feed |
| Discovery | An aggregator's company pages redirected to a second site the environment blocked | Allowlist every redirect target, and list failed sources in the post |
| Agents | Data that had to pass through the assistant to be stored was the bottleneck | Keep scripts and data where a fresh session can fetch them as files, and verify the script by hash before running it |
| Working style | Plan first, ask scope questions, then build in slices | Keep each slice shippable and keep storage choices in one place |
| Scheduling | A post set for 6:52 PM went out at 6:58 PM for a 7:00 PM target | Schedule deadline posts at least 20 minutes early |

## Morning post format

```
Frontier lab map, morning
• Failed: <N> feeds (<status>), <company> day <N>, counts held from last run
• Roles: <total> open, <+/-N> vs last run, <boards read> of <boards> boards read
• Largest moves: <company> <before>→<after>, ...
• Research: <companies> checked, <N> priorities changed, <what could not be verified>
```

Failures go first. A reader should know what the numbers are missing before reading the numbers.
