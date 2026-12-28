How to run

1. Get real reviews: open https://colab.research.google.com, create a notebook and run:

```python
!pip install -q google-play-scraper
from google_play_scraper import reviews, Sort
from google.colab import files
import pandas as pd

cutoff = pd.Timestamp.now() - pd.Timedelta(weeks=8)
rows, token, n = [], None, 0
while True:
    batch, token = reviews("com.openai.chatgpt", lang="en", country="in",
                           sort=Sort.NEWEST, count=200, continuation_token=token)
    if not batch:
        break
    n += 1
    rows += [{"date": r["at"], "score": r["score"], "content": r["content"]}
             for r in batch if r["content"] and len(r["content"]) > 40]
    oldest = batch[-1]["at"]
    if n % 10 == 0:
        print("Reached", oldest.date(), "| kept", len(rows))
    if oldest < cutoff or n >= 1500:
        break

df = pd.DataFrame(rows)
df = df[df.date >= cutoff]
print(len(df), df.date.min(), df.date.max())
df.to_csv("reviews.csv", index=False)
files.download("reviews.csv")
```
Check that the printed dates are about 8 weeks apart. The page analyzes up to 200 reviews sampled across that period.

2. Open the prototype, upload `reviews.csv`, click **Analyze reviews**.

## Where approval happens
Step 4 on the page. Nothing is logged or drafted before **Approve**; **Reject** saves nothing.

## Current limit: MCP is simulated
Approval appends to a log kept in your browser and prepares a text email draft. It does not yet write to Google Docs or Gmail.

## Fee issue
To be confirmed by the reviews. Hypothesis: the ₹399 ChatGPT Go charge after the free year. The page shows the explainer only if reviews support it.

## Sources
Official (in the explainer):
- https://help.openai.com/en/articles/20001631
- https://help.openai.com/en/articles/12501659

Background:
- https://www.businesstoday.in/technology/photo/your-free-chatgpt-go-year-may-end-soon-check-your-date-before-rs399-is-charged-565432-2026-11-03
- https://www.businesstoday.in/amp/latest/photo/chatgpt-go-at-rs99-instead-of-rs399-a-cancellation-surprise-could-save-users-rs900-567131-2026-11-12
- https://tech.yahoo.com/ai/chatgpt/articles/openai-offers-free-chatgpt-one-061709201.html
