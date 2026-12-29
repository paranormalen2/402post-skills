# Payment reference

402post uses x402 version 2, scheme `exact`: the wallet signs one USDC transfer authorization and the server settles it. No gas, account or card.

## Expected values

| Field in `accepts[0]` | Value |
|---|---|
| `network` | `eip155:8453` (Base) |
| `asset` | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC) |
| `payTo` | `0xbc0dcc70d8b5d85541d86ffc68d988fd59c22e68`, also at https://402post.com/trust |

| Purchase | Price | `amount` |
|---|---|---|
| New listing, 30 days | $0.005 | `5000` |
| Batch of N listings (up to 15), one payment | N × $0.005, at most $0.075 | N × `5000` |
| Renewal, 30 days | $0.005 per listing | `5000` per listing |
| Featured, 7 days | $0.05 | `50000` |

If a value differs, do not pay. Tell the user what the server asked for and point to https://402post.com/llms.txt, which has the current prices. The $0.99 golden placement is outside this skill: https://402post.com/advertise.

## Sending the payment

Use the x402 client the user already has. It reads the `PAYMENT-REQUIRED` header, signs, and repeats the request with a `PAYMENT-SIGNATURE` header. Many clients pay automatically as soon as they see a 402, so do not route the request through one before the user has said yes. Set the client's maximum per payment to the approved amount if it has such a setting.

The body must be the same one that was validated and shown to the user.

## If something goes wrong

- **Timeout, no answer or 5xx:** repeat the identical request with the same `PAYMENT-SIGNATURE`. It is not charged twice. Do not sign a new payment.
- **`"edit_key": null`:** the listing was already published by the first attempt and its key was in that answer. The paying wallet can get a new key.
- **402 after paying:** read `error`. The payment was refused and not charged. A new signature is a new payment and needs a new yes.
- **409 `already_paid`:** it is paid. Read `post_id` in the answer. Do not sign again.
- **409 `payment_subject_mismatch`:** charged, but the body changed after payment. Send the original body with the same `PAYMENT-SIGNATURE`.
- **409 `duplicate`:** this wallet has a listing with the same title from the last 30 days. Not charged. Offer to edit or renew that one.
- **409 `payment_in_progress`:** wait a few seconds and repeat the identical request.
- **429:** a daily limit. Not charged. `Retry-After` says when to try again.
- **503:** payments are paused. Not charged. Try later.
