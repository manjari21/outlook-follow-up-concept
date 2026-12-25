# When a reply leaves work unfinished: an Outlook product case study

A product case study and interactive prototype that explores **private follow-up reminders for open requests** in Outlook. When a colleague replies "I'll check with Finance," the request is still open. This concept helps the sender keep track of it without keeping a separate list.

> Independent concept. Not affiliated with or endorsed by Microsoft. The prototype uses sample data and sends no email.

## Links

- **Interactive prototype:** https://outlook-follow-up-concept.vercel.app
- **Portfolio deck (PDF):** [case-study/Outlook-Portfolio.pdf](case-study/Outlook-Portfolio.pdf)
- **Research report (PDF):** [case-study/Outlook-Research-Report.pdf](case-study/Outlook-Research-Report.pdf)

## Try the prototype

1. Open **Q3 budget inputs**. Maya sent the forecast, Noah replied without the estimate, and Sofia still owes the quote.
2. Select a person and choose **Keep waiting**, **Follow up** or **Mark done**.
3. Use **Simulate what happens next** to try a missing reply, a partial reply, an out-of-office reply or a delivery failure.
4. In **New mail**, enter several names separated by commas and select **Track this request** to try group tracking.

Select **Reset demo** at any time to restore the sample data.

## Project structure

```
index.html                         Interactive prototype (one static HTML file, no build step)
case-study/Outlook-Portfolio.pdf   Portfolio deck
case-study/Outlook-Research-Report.pdf  Full research report
```

## Run locally

Open `index.html` in any modern browser. No install needed.
