# 📞 AI Sales Call Analyzer (n8n)

An n8n automation that analyzes real estate sales call transcripts with AI, scores each lead, saves the results to Google Sheets, and emails an alert for hot leads.

I built this to practice workflow automation for a real estate business, where agents spend time reading call notes and deciding who to follow up with first.

![Workflow](screenshots/workflow.png)

## How it works

```
Form  →  AI (Gemini)  →  Google Sheets  →  If score ≥ 8  →  Gmail alert
```

1. **Form:** an agent pastes a call transcript with the client and agent name.
2. **AI analysis:** Google Gemini reads the call and returns structured data:
   - 2-sentence summary
   - budget, location, timeline
   - lead score (1–10) and temperature (Hot / Warm / Cold)
   - the best next step for the agent
3. **Google Sheets:** every call is saved as a new row.
4. **Hot lead alert:** if the score is 8 or higher, the agent gets an email right away.

## Example result

| Client | Budget | Location | Score | Temperature | Next Step |
|---|---|---|---|---|---|
| Sushmita Thapa | $320,000 | De Pere | 9 | Hot | Send 3-bedroom listings and book a showing this weekend |
| Subash Gurung | ~$250,000 (home value) | Green Bay | 6 | Warm | Send a free home value estimate |
| Aakash Shrestha | Not mentioned | Kewaunee | 2 | Cold | Add to newsletter for market updates |

## Tech used

- **n8n** (self-hosted): workflow automation
- **Google Gemini** via Basic LLM Chain + Structured Output Parser
- **Google Sheets API** and **Gmail API** (Google OAuth set up in Google Cloud Console)

## What I learned

- Using a structured output parser so the AI returns clean fields instead of a paragraph
- Setting up Google OAuth credentials (client ID, redirect URI, test users, enabling APIs)
- Referencing data from earlier nodes with expressions like `$('Basic LLM Chain').item.json.output.score`
- Debugging pinned test data and fixing If-node branches

## Try it yourself

1. Install or open n8n.
2. Go to **⋯ → Import JSON** and choose `ai-sales-call-analyzer.json`.
3. Add your own credentials: Google Gemini API key, Google Sheets, Gmail.
4. Create a Google Sheet with these columns:
   `Date | Client | Agent | Summary | Budget | Location | Timeline | Score | Temperature | Next Step`
5. In the Gmail node, change the **To** address to your email.
6. Test with the sample transcripts in `sample-transcripts.txt`.

## Next ideas

- Connect a real website form or call system with a **Webhook** node
- Send hot lead alerts by text message
- Add a dashboard of leads by score and source

## Demo

🎥 Demo video: https://youtu.be/MvNHzjPdZ4M?is=SftFpYvY5wGuBYl3

## Author

**Bibash Chaudhary**, Software Engineering student at UW–Green Bay
[GitHub](https://github.com/DebugWithBibash) · [Portfolio](https://bibash-chaudhary.vercel.app/)

*All names and calls in this project are fake test data.*
