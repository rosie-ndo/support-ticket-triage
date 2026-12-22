# Example: a frustrated customer with a bug

All names, companies and details here are invented.

## Before: the ticket

> **Ticket 4471 - Invoices emailing blank**
>
> **Mon 10:02, Priya (Harbour Physio):** When we email an invoice to a patient from the invoice screen, the PDF they get is blank. Printing it works fine.
>
> **Mon 14:30, Support (Sam):** Thanks Priya, can you try clearing your browser cache and sending again?
>
> **Wed 09:15, Priya (Harbour Physio):** Done that. Still blank. This is the third day now and patients are ringing us asking what they owe. I've had to post invoices by hand. If this isn't sorted this week I'll need to raise it with our director.

## Prompt used

> Triage this ticket.

## After: what the skill produced

## Summary
Invoices emailed from the invoice screen arrive as blank PDFs; printing works. Open three days.

## Type
Bug. Emailing invoices is meant to work, printing the same invoice works, and clearing the cache did not help, so it is not the customer's browser.

## Urgency
Urgent. The customer cannot bill patients by email and is posting invoices by hand.

## Customer mood
At risk. "This is the third day now", "I've had to post invoices by hand", "I'll need to raise it with our director".

## Next step
Raise a bug with the development team, and tell the team lead today because of the mood. Owner: Sam.

## Check before replying
- Can you reproduce it on a test account: email an invoice from the invoice screen and open the PDF?
- Search for other tickets about blank invoice emails in the last week. Not yet confirmed whether other customers are affected.
- Was there a release or template change just before Monday? Not yet confirmed.

## Internal note
Blank PDF when emailing invoices from the invoice screen; printing works; cache clear did not help, so likely a product bug. Customer is at risk (mentions escalating to their director). Next: Sam to reproduce on a test account, check for other reports, raise the bug and let the team lead know today.

## Suggested reply
Hi Priya,

Thanks for trying that, and sorry this has dragged on. Clearing the cache didn't fix it, so the problem is on our side, not with your setup.

I've passed it to our development team as a bug today and asked for it to be looked at as a priority. I'll update you by Thursday midday with where it's up to.

In the meantime, printing still works, so if you print to PDF and attach it to your own email, patients will get a readable invoice.

Thanks,
Sam

## Bug report
```
Title: Emailed invoice PDF is blank (invoice screen)
Steps to reproduce:
1. Open any invoice on the invoice screen.
2. Choose Email invoice and send it to a test address.
3. Open the PDF attachment.
Expected: The PDF shows the invoice.
Actual: The PDF is blank. Printing the same invoice works.
How many customers: 1 confirmed (Harbour Physio). Others not yet checked.
Ticket: 4471
```
