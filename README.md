# Trade Margin & Dispatch Analyst

A one-page analyst for a Gauteng plumbing, electrical and backup-water contractor. It reads three CSV exports — ad spend, the inquiry log and job cards — and answers four questions with figures computed from those files only:

1. Which no-call-out jobs and suburbs lose money after parts, technician hours and fuel?
2. How do Google Ads, Snupit, Bark, Estate Flyers and Body Corporate compare on revenue collected against net profit?
3. How many quotes are older than 5 days, and what are they worth?
4. Should the Estate Flyers campaign be cancelled when it shows zero tracked inquiries?

Built from the "Industry 2: Home Services" spec in the Gauteng Outreach Pack.

## Running it

Open `index.html`. It is one self-contained file: no build step, no dependencies, no network calls, no sign-in. The built-in sample (90 days, fictional, clearly labelled) loads first; "Load your own exports" reads your three CSVs in the browser and never uploads them.

## Expected columns

`marketing_spend.csv`: date, suburb_zone, channel, campaign, spend_zar
`inquiries.csv`: inquiry_id, date, suburb, channel, service_type, callout_fee_charged, status
`jobs_cost_profit.csv`: job_id, inquiry_id, completion_date, technician_van, suburb, service_type, invoice_amount_zar, parts_cost_zar, labour_hours, labour_cost_zar, travel_fuel_zar, net_profit_zar

Column names are matched loosely (case, spaces and underscores ignored, a few aliases accepted). A file missing a required column is rejected with the column named.

## Rules the page follows

- Net profit per job = invoice − parts − labour − fuel. Job-level margin, not company profit; overheads are not in these exports.
- A job counts only when parts, labour and fuel are all present. Blank-cost job cards are excluded and counted in Data checks.
- Jobs are attributed to a channel through the inquiry that produced them. Unmatched jobs are shown separately, never spread across channels.
- No-call-out work means the inquiry carries a zero call-out fee.
- Quote age is measured to the last date in the inquiry export, not to today.
- Where a figure cannot be computed (for example quote value, which the inquiry schema does not carry), the page says which field is missing instead of estimating one.

## Note on the spec

The spec's `inquiries.csv` has no quote value and no quote sent date, so its own question 3 ("how much revenue is trapped in pending quotes older than 5 days") cannot be answered in rand from that schema. The page counts stalled quotes and names the two fields needed rather than inventing a value. The spec also asks for a HoloViz Lumen / LLM chat layer; this build keeps the analysis deterministic in the browser so it runs on free static hosting and every figure is reproducible from the files.
