# GoPay Tokenization And GoPayLater Playbook

Use this with BI-SNAP when the merchant asks for GoPay account linking, linked GoPay wallet payments, GoPayLater, account unlinking, binding inquiry, `Authorization-Customer`, or payment option token bugs.

Always refresh current docs from `https://docs.midtrans.com/llms.txt`, especially Account Linking API, Get Auth Code API, Binding API, Binding Inquiry API, Unbind API, Direct Debit API GoPay Tokenization, account-linking/unlinking notification, and GoPay tokenization sandbox testing. For concrete tokenization sandbox checks and credential-safe evidence, use [sandbox-interaction-helper.md](sandbox-interaction-helper.md).

## Separate The Flows

Do not collapse these into one request shape:

- **One-time GoPay/ShopeePay/DANA Direct Debit**: customer pays through a redirect/deeplink without stored customer authorization token.
- **Account linking**: customer authorizes the merchant to link a GoPay account.
- **Linked GoPay wallet payment**: merchant charges using stored customer authorization and current wallet payment option token.
- **GoPayLater payment**: merchant charges using current `PAY_LATER` payment option token, only when activated and available for the linked account.
- **Pre-Auth payment**: merchant reserves the linked wallet balance first (`/v1.0/auth/payment`), then captures or voids it. Separate endpoints from Direct Debit; see [Pre-Auth Flow](#pre-auth-flow-authorize-capture-void).
- **Unlinking**: merchant or provider removes the authorization and local token state must be cleared/reconciled.

## Token-First State Model

Key integration lesson: the durable credential is the customer authorization token, not a legacy account id.

Persist server-side:

- user/customer id,
- linking state/CSRF state,
- linking reference,
- customer authorization token,
- token expiry if provided,
- account/payment options from Binding Inquiry,
- last inquiry timestamp,
- linked/unlinked status and status reason,
- non-sensitive provider metadata for audit.

Never return customer authorization tokens, auth codes, payment option tokens, seamless signatures, or provider secrets to the browser.

### Migrating Legacy `account_id` Links

Customers linked through the legacy (classic Core API) GoPay Tokenization flow do not need to relink for BI-SNAP. Swap each stored `account_id` for a customer authorization token with Binding Inquiry:

- do not send `Authorization-Customer` in the header,
- send the legacy id in the body as `additionalInfo.accountId`,
- persist the returned `additionalInfo.accessToken` and use it as `Authorization-Customer` from then on.

If the legacy link is already inactive, inquiry returns `4030818` (Inactive Card/Account/Customer). Source: `https://docs.midtrans.com/reference/binding-inquiry-api`.

## Account Linking Flow

Expected shape:

1. Get B2B access token.
2. Start Get Auth Code request on the correct app/merchant host from current docs.
3. Include merchant handle, redirect URL, language, state/CSRF value, and seamless data/signature when required.
4. Redirect user to GoPay authorization.
5. On return, validate state before binding.
6. Call Binding API with auth code.
7. Store returned customer authorization token and safe account metadata.
8. Call Binding Inquiry to confirm linked state and load current payment options.

**Host gotcha**: `get-auth-code` uses the `merchants-app` host (`merchants-app.midtrans.com` / `merchants-app.sbx.midtrans.com`), while binding, inquiry, unbind, and Direct Debit use the BI-SNAP merchant host (`merchants.midtrans.com` / `merchants.sbx.midtrans.com`). Verify current docs and merchant configuration before coding.

**Seamless data signing**: when current docs require a `seamlessData` field, the value must be **URL-encoded with `encodeURIComponent(...)` before** RSA-SHA256 signing with the merchant private key. The query-string layer then handles outer encoding. Signing the raw, un-encoded seamlessData produces signatures the provider silently rejects. This is one of the most expensive sandbox debugging traps in GoPay linking.

**Merchant handle vs merchant id**: many merchants need two distinct identifiers:

- A **linking merchant handle** used in `get-auth-code` and Binding (often a UUID-like value provided by Midtrans during onboarding).
- A **charging merchant id** used in Direct Debit charges and QRIS (the standard `merchantId`).

Use separate env vars (e.g., `BISNAP_GOPAY_MERCHANT_HANDLE` for linking, `BISNAP_GOPAY_MERCHANT_ID` for charging). Conflating them is a common source of "linking works, charging fails" or vice versa.

## Binding Inquiry Before Payment

Call Binding Inquiry before tokenized wallet or PayLater payment because payment option tokens can change. Binding Inquiry can also return a **rotated `customer_authorization_token`** in `additionalInfo.accessToken`; treat the inquiry response as the source of truth and persist the latest token immediately. Refusing to refresh leads to "valid yesterday, rejected today" failures.

For linked wallet:

- require an active `GOPAY_WALLET` option,
- use `Authorization-Customer`,
- use the current account/payment option token required by docs,
- disable or route to linking when unavailable.

For GoPayLater:

- require merchant activation,
- require linked account,
- require active `PAY_LATER` option from inquiry,
- keep hidden or disabled until sandbox smoke is verified,
- include risk/additional data required by Midtrans before production.

Payment option names you may see:

| Value | Meaning | Where it appears |
| --- | --- | --- |
| `GOPAY_WALLET` | GoPay balance (Saldo) | Binding Inquiry, Direct Debit and Pre-Auth requests, responses |
| `PAY_LATER` | GoPayLater | Binding Inquiry, Direct Debit requests, responses |
| `GOPAY_SAVINGS` | GoPay Tabungan by Jago | Binding Inquiry options; payment option used in Direct Debit responses, notifications and Get Status |
| `GOPAY_WALLET_POCKET` | Not defined in the docs | Allowed `payOption` value on Pre-Auth (`/v1.0/auth/payment`) only |

Direct Debit request docs list only `GOPAY_WALLET` and `PAY_LATER` as `payOption` input. Pre-Auth lists `GOPAY_WALLET` and `GOPAY_WALLET_POCKET`. A customer upgrading to GoPay Tabungan is one reason the payment option token changes, so refresh inquiry before each payment. Sources: `https://docs.midtrans.com/reference/direct-debit-api-gopay-tokenization`, `https://docs.midtrans.com/reference/auth-payment-api-gopay-tokenization`, `https://docs.midtrans.com/reference/binding-inquiry-api`.

## Pre-Auth Flow (Authorize, Capture, Void)

Pre-Auth reserves the linked customer's balance first and deducts it later. It needs a linked account, and Midtrans must enable it for the merchant. It supports only No PIN transactions.

| Step | Path (POST, BI-SNAP host) | Service code | What it does | Key fields |
| --- | --- | --- | --- | --- |
| Authorize | `/v1.0/auth/payment` | 63 | Reserves the balance, nothing is deducted yet | `Authorization-Customer` header, `partnerReferenceNo`, `merchantId`, `amount`, `additionalInfo.payOptionDetails[].payOption` and its `additionalInfo.paymentOptionToken`, optional `additionalInfo.validUpTo` |
| Capture | `/v1.0/auth/capture` | 65 | Deducts the reserved balance | `originalPartnerReferenceNo`, `originalReferenceNo` (or `additionalData.originalExternalId` after an auth timeout), `partnerCaptureNo`, `merchantId`, `captureAmount` (full capture only) |
| Void | `/v1.0/auth/void` | 67 | Releases the reserved balance without deducting | `originalPartnerReferenceNo`, `originalReferenceNo` (or `additionalData.originalExternalId`), `partnerVoidNo`, `merchantId` |

How it differs from Direct Debit (`/v1.0/debit/payment-host-to-host`, service code 54):

- Direct Debit deducts in one call; Pre-Auth needs a second call (capture) to move money.
- An authorization that is not captured before `validUpTo` is cancelled automatically. `validUpTo` is ISO 8601, minimum 20 seconds, maximum 180 days, default 7 days.
- Void is the Pre-Auth release path. The generic Cancel API section for "GoPay Tokenization (non Pre-Auth)" is for Direct Debit payments.
- Refund and Get Status work for both.

Sources: `https://docs.midtrans.com/reference/auth-payment-api-gopay-tokenization`, `https://docs.midtrans.com/reference/cancel-api`.

## Unlinking And Notifications

Unbind through the provider API using the current customer authorization rules. On success, clear or mark local token state as unlinked.

Account-linking/unlinking notifications should:

- verify signature/authenticity,
- store or log a safe receipt,
- reconcile local linked/unlinked status,
- fall back to Binding Inquiry when notifications are missing or ambiguous.

## Sandbox Testing

Sandbox hosts: Get Auth Code on `merchants-app.sbx.midtrans.com`, other BI-SNAP APIs on `merchants.sbx.midtrans.com`. For GoPay Tokenization in sandbox:

- `X-PARTNER-ID` = sandbox MID,
- `merchantId` in Get Auth Code = sandbox payment handle (UUID format),
- ask the Midtrans sales representative for both values.

Only these public sandbox test accounts work. PIN `112233` and OTP `987654` complete linking and payment.

| Phone number | Payment option | Scenario |
| --- | --- | --- |
| `+628215023424`, `+628242974268` | GoPay Saldo | Happy flow |
| `+380441234567`, `+380441234568`, `+918877661234`, `+918877661235` | GoPay Saldo | Happy flow |
| `+628271939753` | GoPay Saldo | GoPay blocked |
| `+628242014881` | GoPay Saldo | Insufficient balance |
| `+628237435829` | GoPay Saldo | Promotion available |
| `+628103001242` | GoPay Later | Happy flow |
| Any unregistered number | GoPay Saldo | Not registered: GoPay shows the account creation webview |

Links made in the old sandbox or staging do not work in the new sandbox; link fresh with these numbers. Test balances are shared across all merchants. Source: `https://docs.midtrans.com/reference/testing-gopay-tokenization-bi-snap-on-sandbox`.

## Debugging Symptoms

| Symptom | Likely cause | Direction |
| --- | --- | --- |
| Linked payment says invalid customer token | Wrong/expired customer authorization token, wrong environment, or token not stored from binding | Re-run inquiry, verify env, inspect token persistence. |
| PayLater visible but charge fails | Merchant/account not activated or no active `PAY_LATER` option | Gate UI by activation plus Binding Inquiry result. |
| Wallet worked before but now fails | Payment option token changed | Refresh Binding Inquiry immediately before payment. |
| Relinking same phone fails | Merchant account may need relinking support or local state is inconsistent | Check current docs and Midtrans activation/support notes. |
| Logs leak auth code or option token | Redaction missing | Add allowlist logging and redact token-like fields. |
