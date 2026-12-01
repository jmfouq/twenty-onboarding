# Worked example: a quote engine

## What to gather from the user

| Topic | Questions | Why |
|---|---|---|
| Today's process | Who makes quotes? From what? In which tool? How long? What goes wrong? | Shows what to automate first |
| A sample quote (PDF) | Share a typical quote, anonymised | The PDF template: layout, mentions, numbering |
| Catalog and prices | Products/services, price lists, units, currencies, taxes; where they live | Becomes the Product object and the price rules |
| What a rep can do alone | Products, quantities, discount up to X %, payment terms within a range | Rules the app checks automatically |
| What needs approval | Discount above X %, custom terms, margin below Y, amount above Z; who approves, how fast | The approval workflow |
| After the quote | Sent from Twenty? Attached to the deal? Signed? Becomes an order/invoice? Deal stage change? | The end of the flow |

## Target flow

```
Deal → [Build quote] → lines + discounts checked
     → within rules?  yes → PDF generated → attached to the quote → sent / downloaded
                       no  → status "Pending approval" → task for the approver
                             → approved → PDF generated …   refused → back to the rep
Quote accepted → deal stage moves on (workflow)
```

## Split: configuration vs app

| Part | Built as |
|---|---|
| Product, Quote, Quote line objects and relations | Configuration (pillar 1) |
| Quotes tab on the Opportunity page | Configuration (pillar 2) |
| Approval workflow and tasks; stage change when accepted | Configuration (pillar 3) |
| "Build quote" widget or button on the Opportunity, line totals, discount rules | App |
| PDF generated from the template, numbered, attached to the quote | App |

## First version scope

One currency, one tax rule, one template, one approval threshold. Everything else in a "later" list.
