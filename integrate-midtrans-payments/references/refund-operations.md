# Refund Operations Playbook

Use this when the merchant needs to issue refunds — full, partial, customer-requested, fraud-driven, or chargeback-adjacent. Refunds are nearly always required at go-live; missing this path is a common production blocker.

Always refresh current docs from `https://docs.midtrans.com/llms.txt`, especially Refund Transactions, Direct Refund Transaction, Refund API (BI-SNAP), and the per-method refund FAQs.

Before building refund code, complete [merchant-readiness-preflight.md](merchant-readiness-preflight.md). Confirm which payment methods the merchant supports and which actually allow refund — not all methods refund. Current docs support the refund API only for `credit_card`, `gopay`, `shopeepay`, `dana`, `ovo`, `qris`, `kredivo`, and `akulaku`. Bank transfer (VA, Mandiri bill) and OTC (Alfamart, Indomaret) are not refundable through Midtrans, so route those to merchant-side manual resolution instead of calling refund endpoints. The same applies to a refundable method after its refund window closes.

## Contents

- Three Refund Surfaces
- Snap And Classic Core API Refund
- BI-SNAP Refund
- Refund State Transitions
- Idempotency And Locking
- Per-Method Refund Windows
- Common Gotchas
- Refund Production Checklist

## Three Refund Surfaces

| Surface | Endpoint | Use when |
| --- | --- | --- |
| Refund | `POST {host}/v2/{order_id or transaction_id}/refund` | The single refund endpoint for every Snap/Core API refund use case |
| Direct refund (legacy) | `POST {host}/v2/{order_id or transaction_id}/refund/online/direct` | Only for existing merchants already integrated with it; do not use for new builds |
| BI-SNAP refund | `POST {host}/v1.0/debit/refund`, `/v1.0/qr/qr-mpm-refund`, or `/v1.0/auth/refund` | Payments made through BI-SNAP GoPay products (see BI-SNAP Refund) |

The surfaces are not interchangeable. Pick based on the original payment's product:

- Original via Snap or classic Core API → use `/refund`. Current docs: "Merchant can now just use 1 refund endpoint `/refund` for all refund usecases."
- Original via a BI-SNAP GoPay product (GoPay, GoPay Tokenization, GoPay QRIS) → use the matching BI-SNAP refund path. Do not assume BI-SNAP VA or bank-transfer transactions are refundable.
- Original via Payment Link → use `/refund` (Payment Link wraps Snap/Core).

## Snap And Classic Core API Refund

### Refund

`POST {host}/v2/{order_id or transaction_id}/refund`:

```json
{
  "refund_key": "merchant-refund-uuid-2026-06-04-001",
  "amount": 50000,
  "reason": "Customer requested partial refund"
}
```

- The path accepts the merchant `order_id` or the Midtrans `transaction_id`. GoPay Static QRIS transactions (since January 2024) can only be refunded with the `transaction_id`: there is no merchant-created order, so store the `transaction_id` from the settlement notification.
- `refund_key` is optional but recommended. Allowed characters are letters, numbers, dash (`-`), and underscore (`_`). Use the same key to retry the same refund request, and a new key for a new refund. If you omit it, Midtrans treats the call as a new request and generates a key. A retry with the same key works only up to 7 days after the first attempt; after that, the key cannot be used again and a new refund needs a new key.
- `amount` is integer IDR and optional. Omit it for a full refund. ShopeePay and OVO do not support partial refund, so always omit `amount` for them.
- `reason` is optional (max 255 characters). It is mandatory for card payments with BNI as acquiring bank; if you leave it out there, Midtrans sends "refund request from merchant" to BNI. For GoPay and GoPay Tokenization, the customer sees `reason` in their GoPay transaction history.

Response: `status_code: "200"` with `transaction_status: "refund"` (full) or `"partial_refund"` (partial), plus `refund_amount`, `refund_key`, and `refund_chargeback_id`. Errors: `412` (merchant cannot modify the status of the transaction, for example not `settlement`), `414` (invalid amount), `406` (duplicate refund ID). Card refunds can also be declined by the issuing bank, because card networks require a real-time refund authorization.

Notifications: Midtrans sends two refund notifications for the same refund — first without and then with `bank_confirmed_at` on the entry in `refunds[]`. Docs suggest using the later one, with `bank_confirmed_at`, to mark the refund as confirmed by the bank or payment provider. Record the first one as "refund requested" and move the refund attempt to "confirmed" only when `bank_confirmed_at` is present. Match entries by `refund_key` so the second notification updates the same attempt instead of adding a new one.

### Direct refund (legacy)

`POST {host}/v2/{order_id or transaction_id}/refund/online/direct` takes the same body. Current docs: "Merchant can now just use 1 refund endpoint `/refund` for all refund usecases. Direct Refund endpoint however can still be used for existing merchants." Do not add it to new integrations.

For an existing integration that still calls it: it sends the request directly to the bank or payment provider and updates the status as soon as the result comes back. It supports GoPay, QRIS, ShopeePay, Credit Card (BCA, Maybank, BNI via Cybersource, and BRI acquirers only), Akulaku, and Kredivo. A rejected request returns `status_code: "202"` ("Refund denied by the bank") and `transaction_status` stays `settlement`. HTTP notification is sent only if the refund succeeds.

### Authentication

Same Basic Auth as Snap: `Authorization: Basic base64(serverKey + ":")`. The server key needs the **Refund transaction** capability; without it Midtrans returns 403 Forbidden.

## BI-SNAP Refund

Pick the path by the original BI-SNAP product:

| Original payment | Path | SNAP service code |
| --- | --- | --- |
| GoPay and GoPay Tokenization (non pre-auth) | `POST {host}/v1.0/debit/refund` | 58 |
| GoPay QRIS | `POST {host}/v1.0/qr/qr-mpm-refund` | 78 |
| GoPay Tokenization (pre-auth) | `POST {host}/v1.0/auth/refund` | 69 |

All three need full BI-SNAP transactional headers (access token, X-SIGNATURE, X-EXTERNAL-ID, X-PARTNER-ID, X-TIMESTAMP, CHANNEL-ID).

Body for `/v1.0/debit/refund`:

```json
{
  "originalPartnerReferenceNo": "ORDER-GOPAY-123",
  "originalReferenceNo": "<GoPay order ID from the charge response>",
  "partnerRefundNo": "REFUND-2026-06-04-001",
  "refundAmount": { "value": "50000.00", "currency": "IDR" },
  "reason": "Customer requested",
  "additionalInfo": {}
}
```

- `partnerRefundNo` is the merchant refund ID (analog of `refund_key`): max 64 characters; letters, numbers, dash (`-`), and underscore (`_`). To retry after a timeout, send the same X-EXTERNAL-ID and the same body.
- `refundAmount.value` is a string with two decimals (`"50000.00"`), per BI-SNAP convention. Omit `refundAmount` for a full refund.
- `originalPartnerReferenceNo` (merchant order ID) is mandatory. Also send `originalReferenceNo` (provider ID) or `originalExternalId` (the charge's X-EXTERNAL-ID, for a charge that timed out); when both are present, `originalReferenceNo` is the main identifier.
- QRIS (`/v1.0/qr/qr-mpm-refund`) also needs `merchantId`, and `partnerRefundNo` must equal the request's X-EXTERNAL-ID. Airpay Shopee QRIS supports only full refund and accepts refunds only from 06:00 to 23:55 GMT+7.

Sign the request body with the BI-SNAP transactional HMAC helper (`scripts/sign_bisnap_transaction.py`) and verify the response/notification with the BI-SNAP RSA helper (`scripts/verify_bisnap_notification.py`).

## Refund State Transitions

| From | To | Allowed |
| --- | --- | --- |
| `settlement` | `refund` | ✓ Full refund |
| `settlement` | `partial_refund` | ✓ Partial refund |
| `partial_refund` | `partial_refund` | ✓ Additional partial refund up to remaining balance |
| `partial_refund` | `refund` | ✓ Final partial refund equal to remaining balance |
| `capture` / `authorize` | `refund` | ✗ Use the Cancel API (void) instead |
| `pending` | `refund` | ✗ Use the Cancel API instead |
| `expire` / `deny` / `cancel` | any refund | ✗ No funds to return |

The skill must enforce: refund only against orders that reached `settlement` or an accepted `partial_refund` state. Current docs: "If transaction's status is still `Pending` `Authorize` or `Capture` please use Cancel API instead." The local order must already be paid or fulfilled.

## Idempotency And Locking

Refund is the most common source of double-charge incidents. Apply both:

- **Provider idempotency**: pass `refund_key` (Snap/Core) or `partnerRefundNo` (BI-SNAP) as a deterministic merchant-side ID, e.g., `{order_id}-refund-{counter}`. Use only letters, numbers, `-`, and `_` (strip other characters an `order_id` may contain). A retry with the same `refund_key` is accepted only up to 7 days after the first attempt; after that, start a new attempt with a new key.
- **Local lock**: the refund operation must take a row-level lock on the order (or use an optimistic-concurrency token) before issuing the call. A refund initiated twice in two browser tabs must collapse to one provider call.

Persist on the local order:

- `refund_attempts[]` — each attempt with `refund_key`, `amount`, `status`, `provider_reference`, `created_at`.
- `total_refunded` — running total; reject new refund if `total_refunded + amount > gross_amount`.

## Per-Method Refund Windows

| Method | Refund window | Notes |
| --- | --- | --- |
| Card (BNI, CIMB, Mandiri, BRI, BCA acquirers) | Max 6 months after transaction date | Full or partial. Customer gets funds in 7-14 days, up to 45 days for cross-border cards. Under a facilitator agreement, refunds go directly through the bank, not Midtrans |
| GoPay QRIS on-us (GoPay issuer) | 45 days | Full or partial |
| GoPay QRIS off-us (other issuer) | 7 days | Full or partial; customer gets funds in 15-20 days |
| GoPay Deeplink | 45 days | Full or partial |
| GoPay Tokenization | 180 days | Full or partial |
| Other GoPay transactions | 180 days | Full or partial |
| ShopeePay JumpApp | 365 days | Full only. Request between 06:00 and 23:50 WIB |
| ShopeePay QRIS on-us (ShopeePay issuer) | 365 days | Full only. Same request hours |
| ShopeePay QRIS off-us (other issuer) | 7 days | Full only. FAQ: not refundable for off-us payments from BCA, BNI, and BRI |
| DANA | 45 days | Full or partial |
| OVO | 7 days (regular merchants); 180 days (approved OTA merchants) | Full only |
| Kredivo | 14 days | Full or partial |
| Akulaku | Max 6 months after transaction date | Full or partial |
| Bank Transfer (Permata, BCA, BNI, BRI VA, Mandiri bill) | Not refundable through Midtrans | Use merchant-side manual resolution; do not call refund endpoints |
| OTC (Alfamart/Indomaret) | Not refundable through Midtrans | Confirm the merchant's manual customer-resolution process |

Windows come from the Refund Transactions API reference and the "What payment method that have refund feature?" FAQ. Docs note that providers and Midtrans can impose further limits, so re-check them before go-live.

Surface non-refundable methods and expired refund windows in the admin UI **before** the refund action — letting the operator click "refund" on an unsupported method is bad UX and a support load driver.

## Common Gotchas

- **Forgetting `refund_key` / `partnerRefundNo`**: a transient retry creates two refunds.
- **Sending integer for BI-SNAP `refundAmount.value`**: BI-SNAP requires string with two decimals.
- **Calling refund on a `capture`, `authorize`, or `pending` transaction**: docs route these to the Cancel API (void), not refund. The transaction status moves to `cancel`, not `refund`. Both are terminal but the audit trail differs.
- **Partial refund summing to the full amount**: the transaction status moves to `refund`, not `partial_refund`. Status mapping must accept either as terminal-refunded.
- **Sending `amount` for ShopeePay or OVO**: they do not support partial refund. Send a full refund only.
- **Refunding GoPay Static QRIS by `order_id`**: since January 2024 these transactions can only be refunded with the Midtrans `transaction_id`.
- **Treating the first refund notification as final**: Midtrans sends a second notification with `bank_confirmed_at`. Mark the refund confirmed only on that one, and do not count the same `refund_key` twice in `total_refunded`.
- **Notification arrives before API response**: in rare cases the webhook lands first. Handler must accept both the API response and the notification as valid signals; idempotency keys collapse them.
- **BI-SNAP refund right after settlement**: the call can fail with error code `2007` ("Refund not processable when payment is in progress") while Midtrans still post-processes the order. Retry with backoff (after 1 second, then 5 seconds, and so on).

## Refund Production Checklist

- Refund endpoint chosen per original-payment product (Snap/Core `/refund`, or the matching BI-SNAP path); direct refund only kept for an existing integration.
- `refund_key` / `partnerRefundNo` is deterministic, uses only letters, numbers, `-`, and `_`, and is persisted before the API call; retries with the same key stay within 7 days.
- GoPay Static QRIS refunds use the stored `transaction_id`.
- Local lock prevents concurrent refunds on the same order.
- Total-refunded ledger rejects over-refund attempts.
- Admin UI only exposes "refund" for orders in valid states (`settlement` / `partial_refund`); `pending`, `authorize`, and `capture` use the Cancel API.
- Non-refundable methods, expired refund windows, and full-only methods (ShopeePay, OVO) are surfaced to the operator before they act.
- Refund webhook updates the same order; the refund is marked confirmed only on the notification with `bank_confirmed_at`; reconciliation matches provider-side total to local ledger.
- Sandbox refund tested per method (full, partial, partial-then-full, double-attempt with same key).
- Operator runbook documents how to handle a refund stuck in pending acquirer state.
