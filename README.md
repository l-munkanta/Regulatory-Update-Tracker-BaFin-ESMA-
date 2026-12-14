# Regulatory Update Tracker (BaFin + ESMA)

A weekly automation that collects new publications from Germany's financial supervisor (BaFin) and the EU's securities regulator (ESMA), uses an LLM to summarise each one in plain English, tags which customer processes it may affect, and emails a prioritised digest.

Built in n8n by Lauraine Munkanta, December 2026.

<img width="1443" height="675" alt="Bildschirmfoto 2026-12-14 um 16 14 13" src="https://github.com/user-attachments/assets/0173bf17-86c0-4fc7-afad-a6cd3b597a65" />

## The problem

Operations and product teams at brokerages need to know when a regulator publishes something that affects their daily processes, such as re-KYC, account termination or reporting. Keeping up means reading long documents from several sources, and most publications turn out to be irrelevant (fines against unrelated companies, personnel announcements, studies for listed issuers). Important items are easy to miss.

## What it does

1. **Collects** new items every Monday at 8:00 (Berlin time) from two RSS feeds: ESMA news and BaFin "Regulatory Law and Regulatory Practice".
2. **Skips anything already processed**, so each publication is analysed only once.
3. **Fetches the full article** and extracts the readable text.
4. **Analyses it with an LLM** (Claude Haiku), which returns structured JSON:
   * a 2 to 3 sentence summary
   * affected processes (onboarding/KYC, re-KYC, account termination, customer service, reporting, order execution, product disclosures, none)
   * relevance for a brokerage-as-a-service platform (High, Medium, Low)
   * one suggested action for the team
5. **Writes everything to a Google Sheet**, one row per publication.
6. **Emails a weekly digest**, sorted so High relevance items come first.

<img width="1669" height="888" alt="Bildschirmfoto 2026-12-14 um 16 14 54" src="https://github.com/user-attachments/assets/70b75fe4-dce6-4a49-a727-c25c18c36d3c" />

<img width="1186" height="682" alt="Bildschirmfoto 2026-12-14 um 16 59 55" src="https://github.com/user-attachments/assets/71b23612-2fd9-495f-9c9f-227094996e3e" />

## How it is built

| Step | n8n node | Purpose |
| --- | --- | --- |
| Start | Schedule Trigger (Mondays 8:00) + Manual Trigger | Weekly run, manual run for testing |
| Collect | RSS Read (x2) | ESMA and BaFin feeds |
| Label | Edit Fields | Adds the source to each item |
| Combine | Merge (append) | One list from both sources |
| Deduplicate | Remove Duplicates (previous executions, by link) | Only new items continue |
| Fetch | HTTP Request | Downloads each article, 1 request every 3 seconds with retries |
| Extract | HTML | Pulls readable text, skips menus and footers |
| Analyse | Basic LLM Chain + Anthropic Chat Model | Summary, tags, relevance, action as JSON |
| Parse | Edit Fields | Turns the JSON answer into separate fields |
| Store | Google Sheets (append or update, matched on link) | One row per publication, no duplicates |
| Notify | Code + Gmail | Builds and sends the sorted HTML digest |

The exported workflow is in [`workflow/regulatory-tracker.json`](workflow/regulatory-tracker.json). Credentials are not included; to run it, connect your own Google Sheets, Gmail and AI model accounts in n8n.

## Prompt (version 2)

```
You are a regulatory analyst at a European brokerage-as-a-service platform. It provides securities accounts, order execution and custody to FinTechs and banks, and must meet German (BaFin) and EU (ESMA) rules.

Read the publication below and reply with JSON only, no other text:
{
  "summary": "2 to 3 plain English sentences on what happened or changed, and when it applies",
  "affected_processes": ["one or more of: onboarding/KYC, re-KYC, account termination, customer service, reporting, order execution, product disclosures, none"],
  "relevance": "High, Medium or Low",
  "action_for_team": "one sentence on what an operations or product team at the platform should check"
}

Relevance rules:
- High: a new or changed obligation the platform must act on, or enforcement against a bank, broker or investment firm for failures in anti money laundering, KYC, client onboarding, order execution, transaction reporting, product disclosures (such as PRIIPs key information documents) or the use of AI with clients.
- Medium: consultations, guidance, calls for evidence or supervisory priorities in those same areas, with no immediate obligation.
- Low: everything else, including fines against companies for late financial reports or voting rights notifications, takeover law, personnel news, newsletters, events, education initiatives, studies for listed companies, and topics for insurers, energy markets or clearing houses.
- Similar publications must get the same rating.

Process rules:
- Anti money laundering and customer due diligence count as onboarding/KYC and re-KYC.
- Use "none" only on its own, never together with other processes.

Accuracy rules:
- Only use facts in the text. If something is not in the text, write "not stated". Do not guess dates, amounts or rules.
- Name authorities exactly as the text does. Do not say which authority belongs to which.
- If the text is empty or only contains menus or cookie notices, set summary to "TEXT NOT EXTRACTED", affected_processes to ["none"], relevance to "Low" and action_for_team to "Check this publication manually".
```

The "not stated" rule is there because LLMs tend to fill gaps with plausible but invented details. For regulatory content, a missing answer is safer than a wrong one.

## Results

I ran the same 30 publications (12 ESMA, 18 BaFin) through two prompt versions on 14 December 2026 and compared the outputs.

| Relevance | Version 1 | Version 2 |
| --- | --- | --- |
| High | 4 | 4 |
| Medium | 7 | 2 |
| Low | 19 | 24 |

Version 2 is stricter: the digest now leads with 6 High and Medium items instead of 11, and those 6 are the ones a brokerage operations team would actually act on.

**Version 1: what I found when reviewing the outputs**
* Near identical fines for late financial reports were rated Low in some cases and Medium in others.
* A general ESMA newsletter was rated High.
* One item was tagged "customer service" and "none" at the same time, and an anti money laundering case was tagged only as "reporting".
* One summary called the Federal Office of Justice part of BaFin, which it is not.

**Version 2: what improved**
* **Consistent ratings for similar items:** all 13 fines for late financial reports or voting rights notifications are now Low.
* **Anti money laundering cases rated correctly:** the BaFin orders against State Street Bank International, Deutsche Bank and Cadence Growth Capital are now all High and tagged as onboarding/KYC.
* **Newsletter, tokenisation call and other general news** moved down to Low.
* **No contradictory tags:** "none" never appears together with another process.
* **No misattributed authorities**, and summaries include more exact dates and details.

**Version 2: what still needs work**
* **One remaining inconsistency:** two almost identical PRIIPs fines (missing key information documents) were rated High for one company and Low for the other.
* **Debatable rating:** ESMA's planned 2027 review of AI use in investment services moved from High to Medium. That follows the new rules (no immediate obligation), but it was tagged "product disclosures" when "customer service" fits better.
* **Extraction rule not always followed:** one BaFin circular (a download page) still returned "not stated" instead of the "TEXT NOT EXTRACTED" flag.

## Problems I hit and how I solved them

* **Rate limiting (HTTP 429):** ESMA blocked the workflow when it fetched about 30 pages at once. I added batching (one request every 3 seconds) and automatic retries.
* **Deduplication runs before analysis:** the "only new items" step records links as soon as it sees them. When a later step failed, those publications were marked as seen and would have been skipped. I reset the history manually. A sturdier design would mark items as processed only after they are safely written to the sheet, for example by checking links against the sheet instead.
* **Mixed source labels:** the sheet first wrote "ESMA" for every row because the field was set to fixed text. Switching it to an expression that reads each item's own label fixed it.
* **Vague relevance criteria:** version 1 left "relevance" to the model's judgement, which led to inconsistent ratings. Version 2 defines each level with examples, which fixed most of the inconsistencies.

## What I would build next

* Add a few worked examples to the prompt (one per relevance level) to fix the remaining PRIIPs inconsistency.
* Check the extracted text length in the workflow itself and flag short pages before they reach the AI, instead of relying on the prompt.
* Spot check a sample of summaries against the original publications to measure factual accuracy.
* Mark items as processed only after a successful write, so failures never cause silent gaps.
* Add EBA and Bundesbank as sources, plus BaFin's German pages.
* Share the digest with a few people working in fintech operations and collect feedback on what they actually need.

## Tools

n8n, RSS, HTTP, Claude (Anthropic) via n8n, Google Sheets, Gmail, JavaScript (digest formatting).
