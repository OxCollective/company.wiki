## Pay Yourself ASAP

Due to VAT, we should always try to get paid **immediately** once a client pays us. If Ox gets paid in one month and we get paid the next one, we'll have a gap and have to fund the VAT ourselves, which can be a burden when we have high payments.

## Payment tracker

The [Ox Payments Sheet](https://docs.google.com/spreadsheets/d/1PoZ4mQ4QUqhFUCvuOeValZc2yYwLMw2KHqHLXdQPoZY/edit#gid=0) keeps track of our internal payments. Please keep it up-to-date every time you pay yourself so we have a clean record of it.

## Invoicing

1. Track your hours on the Ox Zoho account
2. Create a **company invoice** through Ox Zoho
    - Include **VAT** and **Leistungszeitraum** for Germany-based clients
    - Check if footer includes the *Leistungszeitraum* and *reverse VAT* disclaimers
    - Check the "terms" (when is payment due)
3. Send invoice to client.


## Getting Paid

When the client pays, you must submit a **personal invoice* from you to Ox. There are some admin steps required for paying ourselves. Please make sure you do every step when you get paid. See checklist below for details.

1. **Do Ox Admin**
    - Add _client invoice_ to Dropbox (invoices folder)
    - Mark _client invoice_ as paid on Zoho
2. **Create Your Personal Invoice**
    - Charge VAT (19%)
    - Include Leistungszeitraum
    - [optional] Reference the Ox invoice(s) ID tied to your invoice (same format as below)
3. **Pay Yourself**
    - Transfer money to your personal account
        - _Verwendungszweck_: `[name], Invoice [number]`
        - Example: `Nando, Invoice 0032`

4. **Update The Records**
    - Add invoice to your personal records
    - Add invoice to Ox's receipts folder
    - Add salary expense on Ox Zoho
    - If a [VAT advance]() is required, fill out [excel sheet](https://docs.google.com/spreadsheets/d/1PoZ4mQ4QUqhFUCvuOeValZc2yYwLMw2KHqHLXdQPoZY/edit#gid=1314563129)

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

### VAT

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