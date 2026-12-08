# Research Data Analyst: interview exercise

UCSF Transplant Anesthesia Research Group

The same instructions are in [`INSTRUCTIONS.html`](INSTRUCTIONS.html) (download and open in a browser). Column definitions: [`data/data_dictionary.md`](data/data_dictionary.md).

| Language | Format | AI tools | Send us |
|---|---|---|---|
| R or Python | One notebook | Allowed | Rendered notebook, before the interview |

## What to do
1. Read the [data dictionary](data/data_dictionary.md).
2. Do the two tasks below in one notebook: R Markdown / Quarto, or Jupyter. Run it top to bottom so the output shows.
3. End the notebook with a few lines: the checks you ran and anything odd you found.
4. **Before your interview starts**, email us the rendered notebook (HTML or PDF, with all output showing) by replying to your interview invitation. You will walk us through that version.

## The exercise (~20 min)

### Task A · Match a site's file to our registry
Files: `data/registry.csv` (ours) and `data/site_upload.csv` (sent by a site). Ignore `crrt` and `dialysis`.
1. **Match** by MRN. Report: how many matched · which registry patients are missing from the upload · which upload rows aren't in the registry.
2. **Agreement** on `age` and `donor_type` for the matched patients. Ages within 1 year count as agreeing. Report per variable: number compared · % agreeing · `record_id`s that disagree.
3. **Lab values** only the site has: `creatinine_72h`, `fibrinogen_preop`. Summarise each (n, missing, median, range). Does anything look wrong?

### Task B · A multi-center extract
Files: `data/redcap_extract.csv` (our database) and `data/srtr_txli.csv` (the national transplant registry, SRTR).
1. **Cases per center** with a transplant in 2025.
2. **Link** REDCap to SRTR. Which columns identify the same case in both files? Show how you checked that this link is reliable, report how many cases linked and which didn't, and note any limitations.
3. **Agreement per center**, for all linked cases, for sex and for MELD within ±3 points.

Know before you start:
- `id` is numbered by each center.
- `sata_id_casedate` is shifted by up to ±60 days for privacy; each site applies the shift when it prepares its export. `month_year` is the true month.
- SRTR codes differ: `can_gender` is M/F (REDCap: 0 = male, 1 = female). `can_last_srtr_lab_meld` = 6200 + MELD score; values outside 6206–6240 are status codes, not scores.
