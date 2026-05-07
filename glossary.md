# Team A — Glossary

Terms used across Team A's payments services. When other teams' docs use these terms, this is the source of truth.

- **Charge** — a successful capture of funds from a customer's payment method. Distinct from "authorisation," which reserves funds without capturing.
- **Idempotency key** — a client-supplied string that makes a request safely retryable. Stored for 24h; collision with a different body returns 409.
- **Merchant currency lock** — once a merchant takes their first charge, their currency is fixed. Changing it requires a manual ops ticket.
- **Payment method** — a tokenised reference to a card or bank account, owned by the upstream vault service. Team A never sees raw card numbers.
- **Payout** — money moving *out* of the platform to a merchant's bank. **Owned by Team D, not Team A.**
- **Refund** — returning funds for a previously captured charge. Partial refunds allowed; reason code required.
- **Settlement** — the daily reconciliation between charges, refunds, and the acquirer's bank statement. Internal; not exposed externally.
- **Vault** — the upstream service that holds tokenised payment methods. Owned by the platform team.

- **Acquirer** — the bank that processes card transactions on behalf of the merchant. Internal partner; not exposed via the API.
