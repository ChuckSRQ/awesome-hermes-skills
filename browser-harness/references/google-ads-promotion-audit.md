# Google Ads promotion and spend audit

Use this when a user asks whether an account earned an advertised Google Ads credit.

## Procedure

1. Use the authenticated account page the user named. Confirm account name and promotion identity from the rendered page, and read the offer amount, required spend, redemption date, completion deadline, credit status, credited amount, and expiration. Keep identifiers and payment details out of the report unless necessary.
2. Open Billing activity and identify the campaign-cost rows from the redemption date through the latest reporting date. Sum the campaign `Costs` entries, not payments, payment adjustments, running balance, or a monthly net-cost figure. Payment rows are cash movements, not ad spend. Use the offer's exact date window and avoid including spend before redemption.
3. Google Ads billing tables may virtualize rows. Use the visible `Show rows` control to increase page size (for example 100), then scroll the table's actual scrollable container and collect overlapping batches of rendered `.particle-table-row` text. Deduplicate rows by their rendered content, classify campaign rows separately from payment rows, and reconcile collected transaction count against the UI's total row count before summing. A rendered body-text dump alone may contain only the currently mounted rows.
4. If useful, compare with Billing summary monthly net costs as a cross-check, but label that figure separately. Credits and adjustments can make monthly net cost differ slightly from campaign cost rows; never silently substitute one for the other.
5. State the arithmetic and cutoff date. Separate what the account data supports from Google's decision: meeting the spend threshold is evidence of qualification, while a `Processing` status or blank `Credits granted` field means the credit has not yet been posted. Do not promise issuance. If qualifying spend is above threshold but credit remains pending, recommend contacting Google Ads billing support with the offer details and spend evidence.
6. Do not make payments, change campaigns, submit support forms, or otherwise modify the account as part of a review unless the user separately authorizes that action.

## Reporting pattern

Give a direct conclusion first, then the eligible campaign spend by date or month, threshold margin, current promotion status, and one next move. Keep payments and account balance out of the spend total. If a report is still processing, say both things plainly: the spend appears to meet the requirement, but the credit is not yet shown as granted.
