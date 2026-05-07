# Payments — Glossary

Terms used across the payments domain. When other services' docs use these terms, this is the source of truth.

- **Acquirer** — the bank that processes card transactions on behalf of the merchant. Internal partner; not exposed via the API.
- **Charge** — a successful capture of funds from a customer's payment method. Distinct from "authorisation," which reserves funds without capturing.
- **Idempotency key** — a client-supplied string that makes a request safely retryable. Stored for 24h; collision with a different body returns 409.
- **Merchant currency lock** — once a merchant takes their first charge, their currency is fixed. Changing it requires a manual ops ticket.
- **Payment method** — a tokenised reference to a card or bank account, owned by the upstream vault service. Raw card numbers never reach the payments API.
- **Payout** — money moving *out* of the platform to a merchant's bank. Out of scope for the payments API.
- **Refund** — returning funds for a previously captured charge. Partial refunds allowed; reason code required.
- **Settlement** — the daily reconciliation between charges, refunds, and the acquirer's bank statement. Internal; not exposed externally.
- **Vault** — the upstream service that holds tokenised payment methods.
