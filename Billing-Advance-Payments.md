---
# Attention

Since we decided to stop invoicing Ox personally, this procedure is no longer necessary.

---

1. [Advance Payments]()
    1. [Foreign Currency Advances]()
2. [Foreign Currency Payments]()
    1. [Exchange rate = flexible internal rate]()
    2. [VAT Advances]()
    3. [Example foreign client payment flow]()

## Advance Payments

When a client pays an advance upfront (say 25%), that money should be split equally between the members involved in the project, and then that amount should be discounted from the upcoming invoices.

The exception to this would be if a member predicts very little involvement with the project, in which case they can just invoice the hours they used exactly. This can be agreed in the beginning of the project.

On the following invoice, make sure to *include a line* subtracting the amount received in advance.

### Foreign Currency Advances

To simplify, the amount received should be split in half. No exchange rates (or day rates) should be needed.

## Foreign Currency Payments

### Exchange rate = flexible internal rate

Ox can invoice clients in their native currency. However, we always get paid in EUR, and that's subject to the exchange rate of the day.

Our rate to the client in their currency should be fixed and agreed upon in the beginning. However, on our own invoices to ox, our rates will vary according to the exchange rate of the invoice date, so we don't charge Ox more than we were paid.

To sum it up:
- Charge the client an agreed *day rate* in their native currency
- When invoicing Ox, convert that same *day rate* to EUR using the payment date's currency exchange rate (preferably use the *bank transfer*'s exact rate, usually identified in the transfer notes, otherwise use the [ECB exchange rate](https://www.ecb.europa.eu/stats/exchange/eurofxref/html/eurofxref-graph-usd.en.html))
- Include your hours/days in the invoice and that calculated rate (plus VAT)

You can then choose then to leave the VAT amount in the Ox account, or just save it in your own bank and pay the VAT personally.

### VAT Advances

VAT is a neutral tax so Ox will get paid back for it. However, as foreign clients aren't charged VAT, the procedure is as follows:
- Invoice Ox as explained above, but don't pay yourself yet!
- Transfer to the Ox account the exact VAT amount you're owed, with the note:

```
[name], Invoice [number]
Ox VAT advance
```
- Now pay yourself for the *full invoice*

#### Get Your VAT Back
Make sure you add the VAT value to the [Ox Payments Sheet](https://docs.google.com/spreadsheets/d/1PoZ4mQ4QUqhFUCvuOeValZc2yYwLMw2KHqHLXdQPoZY/edit#gid=1314563129). Ox will get paid back for that VAT by the Finanzamt, so you can transfer that amount back into your account (make sure you mark it as PAID on the sheet!).

### Example foreign client payment flow:

1. Ox invoices client USD 1000
	- Hourly rate: USD 100
	- Hours: 10

2. Client transfers to Ox USD 1000
	- Transfer rate (EUR/USD): 1,­139500
	- Total in EUR: 877.58 (rounded)

3. Nando invoices Ox EUR 522.172
	- Hourly rate: € 87.76 (rounded)
	- Hours worked: 5
	- Total invoiced: € 438.8 + 19% VAT = € 522.172
	
4. Nando transfers to Ox account € 83.372, with the note:

```
Nando, Invoice 230
(Ox VAT advance)
```

5. Nando adds his VAT amount to the Google Doc for tracking

6. (Finanzamt pays back VAT) Nando transfers € 83.372 back to his account, with the note:

```
Nando, Invoice 230
(Ox VAT recoup)
```

7. Nando marks Google doc as recouped (dropdown yes)