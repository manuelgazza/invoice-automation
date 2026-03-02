# Invoice Automation 🧾

**Automated invoicing for your automation services.**

## Features

- **Auto-Invoice Generation** - From subscriptions/usage
- **Fatture in Cloud Integration** - Italian invoicing
- **Stripe Integration** - Payment processing
- **PDF Generation** - Professional invoices
- **Recurring Invoices** - Monthly/annual billing
- **Payment Tracking** - Paid/overdue status

## Supported Providers

| Provider | Status | Features |
|----------|--------|----------|
| Fatture in Cloud | 🔄 In Progress | Create, send, track |
| Stripe | 🔄 In Progress | Payments, subscriptions |
| Quadrato | 📋 Future | Italian fiscal compliance |

## Architecture

```
┌─────────────────────────────────────┐
│       Invoice Automation                 │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐    │
│  │   Invoice Generator          │    │
│  │   - From subscription       │    │
│  │   - From usage metrics      │    │
│  │   - Manual creation        │    │
│  └─────────────────────────────┘    │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐    │
│  │   Provider Connectors        │    │
│  │   - Fatture in Cloud API   │    │
│  │   - Stripe API             │    │
│  └─────────────────────────────┘    │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐    │
│  │   PDF Engine                │    │
│  │   - Professional templates  │    │
│  │   - Multi-currency        │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

## Usage

### Create Invoice

```python
from invoice import InvoiceGenerator

generator = InvoiceGenerator()

# From subscription
invoice = generator.create_subscription_invoice(
    client_id="client_123",
    plan="professional",
    period="2026-03"
)

# Send to Fatture in Cloud
generator.send_to_fic(invoice)
```

### Check Payment Status

```python
status = generator.check_payment("inv_123")
if status.paid:
    print("Invoice paid!")
```

## Status

- [ ] Fatture in Cloud connector
- [ ] Stripe connector
- [ ] PDF generator
- [ ] Webhook handlers
- [ ] Recurring invoice scheduler
