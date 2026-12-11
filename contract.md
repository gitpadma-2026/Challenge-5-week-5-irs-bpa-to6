# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

All twelve fields are required, sent in this order as `dataframe_split` columns, each a number (double):

1. `filing_status`
2. `wages_amt`
3. `taxable_interest_amt`
4. `other_income_amt`
5. `total_income`
6. `agi_amt`
7. `deduction_amt`
8. `deduction_missing`
9. `total_tax_amt`
10. `withholding_amt`
11. `tax_to_agi`
12. `deduction_to_agi`

Leaving out any one of them is a bad request. The call sends a bearer token in the `Authorization` header and waits at most `TIMEOUT_SECONDS` (30 seconds).

## Back on success

Status code 200. The score is the first value under `predictions` in the JSON response (`predictions[0]`), `yes` or `no`: a relative risk indicator, not a finding about the taxpayer.

## Back on failure

`get_score` returns `no score now` in each case, and never a made-up score:

- Refused: status code 401 or 403 (for example a wrong token).
- Bad request: status code 400 (for example a required field left out).
- No answer in time: no status code; the call times out after `TIMEOUT_SECONDS`.
