# Frontier labs map

How Motif tracks hiring at AI labs and AI-native companies from their public job boards, every morning, with a scheduled agent. Open roles are one of the few public signals of where a lab is putting people next, and they change faster than funding news.

The map reads 248 public job boards each morning and keeps sourced profiles of 284 companies. This repo holds the method and the lessons from building it. A public data snapshot will follow in this repo.

## Who it helps

- Practitioners building any scheduled collector over public job boards or similar feeds
- Analysts and investors who want to read hiring as a signal and avoid the usual counting mistakes
- Teams deciding whether a job like this should run in a browser or as a script

## What is in this repo

| File | Use it for |
|---|---|
| [method-notes.md](method-notes.md) | The pipeline, the counting rules, and 14 lessons from building and running it |

## The pipeline in one paragraph

A cloud script reads each company's public job board feed (Ashby, Greenhouse or Lever) in full, 248 boards in under a minute. It stores every open role, compares with the previous run, and classifies titles into role families with a keyword list and an exclusion list. A nightly research pass refreshes 15 company profiles from sourced pages. A morning post reports total open roles, change since the last run, the largest moves by company, and which feeds failed. On a typical day in December 2026 that was about 19,950 open roles, 244 of 248 boards read, and 4 feeds failing.

## Related

- [agent-ops-kit](https://github.com/motifplatforms/agent-ops-kit): the status record and coverage audit that keep this job and about 20 others running
- [agents-that-do-real-work](https://github.com/motifplatforms/agents-that-do-real-work): templates from the series on designing, running and measuring agents in production

## License

MIT. See [LICENSE](LICENSE).

## Feedback

Open an issue if a counting rule here gave you a wrong number, or if you track the same boards and see different totals.
