# Payments API

Team A owns the payments API. This doc is the public contract for other teams who need to take payments.

## Endpoints

### `POST /payments/charge`

Charges a customer's saved payment method.

**Request:**
```json
{
  "customer_id": "cus_abc123",
  "amount_cents": 4999,
  "currency": "GBP",
  "idempotency_key": "checkout-2026-05-07-xyz"
}
```

**Response (200):**
```json
{
  "payment_id": "pay_xyz789",
  "status": "succeeded",
  "captured_at": "2026-05-07T10:31:00Z"
}
```

**Errors:**
- `402 card_declined` — issuer refused; do not retry without user action.
- `409 idempotency_conflict` — the same `idempotency_key` was used with a different body.
- `429 rate_limited` — back off; retry with exponential backoff up to 3 times.

### `POST /payments/refund`

Refunds a previously captured payment.

**Request:**
```json
{
  "payment_id": "pay_xyz789",
  "amount_cents": 4999,
  "reason": "customer_request"
}
```

## Integration rules

1. **Always pass an idempotency key.** We store them for 24 hours. Reusing a key with a different body returns 409.
2. **Currency is per-merchant.** The first charge for a merchant locks their currency; subsequent charges in a different currency return 400.
3. **Webhooks are at-least-once.** Use the `event_id` to deduplicate.
4. **No PCI data crosses our API boundary.** Payment methods are tokenised upstream by the vault service.

## Out of scope

- Subscription billing — owned by Team C, not us.
- Payouts to merchants — owned by Team D.
- Fraud scoring — internal only; not exposed via this API.
