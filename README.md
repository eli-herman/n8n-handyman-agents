# Handyman Agents

Four AI agents in n8n that turn a customer's web form into a priced, scheduled quote email.
Built for the MIS 4357 midterm.

```
Google Form → Sheets trigger → Intake agent → Pricing agent → Calculate Quote (code)
            → Scheduling agent → urgency check (code) → Email agent → Gmail
```

## The agents
| Agent | Job |
|---|---|
| Intake | Matches the customer's own words to one active service in the catalog. If it's unclear, it flags the request for review instead of guessing. |
| Pricing | Reads the base price, travel fee (by ZIP) and urgency fee from Google Sheets. It never adds them up. |
| Scheduling | Proposes three 2-hour slots inside business hours and the urgency window. n8n computes the allowed dates first so the model never works out a weekday itself. |
| Communications | Writes the quote email using only the numbers and times it was given. |

## Why code does the math
The Pricing agent only reports the three fees. A Code node adds them in whole cents,
so the total can't be made up. A $120 faucet replacement with a $100 urgency fee is always $220.00.

A second Code node re-checks the Scheduling agent's dates. If any slot lands after the urgency
window, the request goes to a review inbox instead of the customer.

## Import it
1. In n8n: **Workflows → Import from File** → `handyman-workflow.json`
2. Connect your own Google Sheets, Gmail and OpenAI credentials (each says `REPLACE_WITH_YOUR_CREDENTIAL`)
3. Point the Sheets nodes at your copy of the spreadsheet (`YOUR_SPREADSHEET_ID`), with tabs
   `Customer_Requests`, `Service_Prices`, `Travel_Fees` and `Urgency_Fees`
4. Change `you@example.com` to the inbox that should get review emails
