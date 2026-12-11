# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 15.6 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 1.6 | per second |
| Latency P50 (chart: Latency, p50) | 58 | ms |
| Latency P99 (chart: Latency, p99) | 105 | ms |

Failures I caused on purpose: 3 of my twenty calls: call 4 (a wrong token, 401), call 11 (a required field left out, 400) and call 17 (a timeout far too short, no answer in time). Each returned no score now.

Share of my unbroken calls that failed: 0% (0 of 17)

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0% of my 17 unbroken calls failed (limit 15%) and P99 latency was 105 ms (limit 30,000 ms). The 4XX errors came from the three calls I broke on purpose, so they show my get_score handling failures, not a fault in the endpoint.
