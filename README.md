# Groww Review Pulse: n8n AI Workflow

An n8n workflow that turns raw Groww Play Store reviews into a weekly product pulse and a neutral fee explainer. It runs behind an approval gate. Nothing is written or drafted until a human approves.

Built for Milestone 5 (RAGs & Context Engineering).

## What it does

1. **Review intelligence:** max 5 themes, top 3 themes, 3 verbatim user quotes, and the most-cited fee/charge complaint.
2. **Weekly product pulse:** 250 words or fewer (top themes, user voice, key observation, 3 action ideas).
3. **Fee explainer:** 6 bullets or fewer, neutral, built from groww.in official pages, with 2 official links and a "Last checked" date.
4. **Approval-gated actions ("MCP"):** after approval, the workflow appends to a Google Doc and creates a Gmail **draft**. Nothing is auto-sent.

## Data

- Source: Google Play Store reviews of Groww, scraped with `google-play-scraper` in Colab
- Volume: 2,312 reviews after cleaning
- Period: 11 Oct 2026 to 19 Dec 2026
- Average rating: 3.6
- About 11.3% (~261 reviews) mention a charge/fee keyword
- Sample: `data/groww_reviews_sample.csv` (first 50 rows; columns: index, date, rating, review)

## Workflow (16 nodes)

```
Form Trigger (CSV upload)
  -> Prepare Reviews (Code: CSV parse, sampling, keyword + fee counts)
  -> Config (email, Google Doc ID)
  -> Analyze Reviews (LLM chain 1: themes, quotes, fee issue)
  -> HTTP fetch groww.in/pricing
  -> Build Context (Code)
  -> Write Pulse and Explainer (LLM chain 2)
  -> Parse Outputs (Code: adds links, Last checked, word-count and quote checks)
  -> APPROVAL GATE - Send and Wait (Gmail)
  -> IF Approved
       -> Append to Google Doc
       -> Gmail: Create Draft
```

**Design choice:** facts come from code, language comes from the model. Fee keyword counts are computed over all reviews in a Code node and passed to the prompt, so the LLM cannot invent counts or pick a fee that is rarely mentioned.

## How to run

1. Import `workflow/groww_review_pulse.json` into n8n.
2. Add credentials:
   - Google Gemini (AI Studio API key) for both chat model nodes
   - Gmail OAuth2
   - Google Docs OAuth2
3. Create a blank Google Doc. In the **Config** node, set your email and the Doc ID (the part of the URL between `/d/` and `/edit`).
4. Click **Execute workflow** and open the form URL.
5. Upload the reviews CSV (`index, date, rating, review`).
6. Check the approval email, then click **Approve** (or **Reject** to stop).

## Where approval happens

The **"APPROVAL GATE - Send and Wait"** (Gmail) node emails the full output for review. The **IF Approved** node routes only an approved response to the Google Doc append and the Gmail draft. Reject stops the workflow with no writes and no draft.

## Fee issue identified

**Brokerage and total charges per order.** Users report them as high or unexpectedly deducted, and some compare them unfavourably with flat Rs 10 per-order brokers. Brokerage was the most-cited fee keyword in the reviews; MTF, DP charges and exit load were mentioned far less.

Official equity brokerage: Rs 20 or 0.1% per executed order, whichever is lower (minimum Rs 5). STT, stamp duty, exchange charges and GST are applied on top.

## Outputs

- `outputs/weekly_pulse.md`: weekly product pulse
- `screenshots/`: approval email, Google Doc entry, Gmail draft, workflow canvas

## Sources

1. https://groww.in/pricing
2. https://groww.in/help/stocks,-f&o,-ipo-&-mtf/sx-pricing/what-is-the-charge-for-buy-order-delivery
3. Groww Play Store reviews (google-play-scraper): [add Play Store listing URL]
4. [add any other source you used]

Fee information is taken only from groww.in.

## Demo

[Add video link here]

## Limitations

- Keyword counts are a proxy for fee mentions and can include noisy matches (for example, "cut").
- The pulse reflects review text only. It does not measure how many users misunderstand charges.
- The fee explainer was checked against groww.in on the "Last checked" date and may go stale.

## Tech

n8n, Google Gemini (Flash), Google Docs API, Gmail API, Python (google-play-scraper, Colab)
