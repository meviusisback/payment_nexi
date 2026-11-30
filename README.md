<div align="center">

# payment_nexi

**Odoo 18 payment provider for Nexi XPay Web (REST API with `X-Api-Key`): Hosted Page redirect or embedded card fields at checkout. Odoo never sees the card number.**

[![Release](https://img.shields.io/github/v/release/meviusisback/payment_nexi)](https://github.com/meviusisback/payment_nexi/releases)
[![License: LGPL-3](https://img.shields.io/github/license/meviusisback/payment_nexi)](LICENSE)
![Linux](https://img.shields.io/badge/linux-supported-1793d1)

![Nexi XPay Web at the Odoo checkout: Apple Pay, Google Pay, Card and PayPal, card selected](static/description/checkout.png)

</div>

## Why it exists

Selling online with Odoo on an Italian Nexi terminal means choosing between sending the customer to a hosted payment page or keeping them at checkout — without ever touching card data. This module covers both paths through the Nexi XPay Web REST API, then closes the loop the only safe way: it re-reads the order outcome **server-side** and marks the transaction `done` only when Nexi reports `EXECUTED` for the right amount and currency.

## Features

- **Two checkout modes**: **Hosted Page** (redirect to the Nexi page) and **Embedded Build v3** (card fields inside the Odoo checkout, rendered as Nexi iframes).
- **Server-side verification only**: the outcome is always re-checked with `GET /orders/{reference}` — the browser return is never trusted.
- **Strict close-out**: the transaction becomes `done` only with an `EXECUTED` outcome, a matching currency (required, never skipped) and a captured amount **equal** to the expected one (compared in cents). A higher capture (e.g. a stale session paid twice) becomes `error` with captured-vs-expected in the log, for a refund a human decides on (from Odoo or the Nexi back office). The captured amount is read from the order total first, then from the operation, then from the sum of same-currency captures — decimal formats (euro) are converted, never rejected. Without reliable dates, agreeing operations decide: both `EXECUTED` closes `done` after the amount/currency checks, both unpaid cancels; disagreeing operations stay `pending`.
- **Reconciliation cron**: every 10 minutes the transactions older than 10 minutes without a final outcome are re-checked on Nexi with the same code as the confirmation route — `pending`, or `draft` whose Nexi order was actually created (`nexi_order_started`) — so a payment whose browser return and notification were both lost still closes by itself. `is_post_processed` is not treated as proof of a final gateway outcome. Recent *uncertain* errors (4xx, orderId mismatch, missing currency, partial capture) are re-checked too, with a separate counter. Pending gives up after 72 attempts, uncertain errors after 12; at the cap an `ERROR` log names the reference and the last known captured/expected amount. Transient gateway errors stay `pending`; the HTTP path makes a single call.
- **Explicit outcome mapping**: `AUTHORIZED` stays authorized-but-not-captured; `CANCELED`, `THREEDS_FAILED`, `DENIED`, `DENIED_BY_RISK`, `ERROR`, `DECLINED`, `FAILED`, `VOIDED` and `REFUNDED` cancel the transaction; `THREEDS_VALIDATED` (3DS passed, payment still running) waits briefly like `PENDING`.
- **Seven payment methods** with per-terminal availability:

| Method | Nexi code |
|---|---|
| Card | `CARDS` |
| Google Pay | `GOOGLEPAY` |
| Apple Pay | `APPLEPAY` |
| Bancomat Pay | `BANCOMATPAY` |
| MyBank | `MYBANK` |
| PayPal | `PAYPAL` |
| PayPal Pay in 3 | `PAYPAL_PAGAIN3` |

- **Per-terminal method check**: the **Check methods on Nexi** button tests the terminal and stores the result **for that provider only** — two Nexi providers in the same database can offer different methods. A timeout or broken configuration never hides a method, only an explicit refusal from Nexi (*service not enabled*) does. The `Hidden on every Nexi terminal` flag on the payment method hides it everywhere, by hand.
- **OneClick saved cards** (Hosted Page): creates and reuses a Nexi contract per terminal. At checkout the saved cards are listed, the card the customer picks wins over automatic reuse, and *Use a new card* really starts a new card without sending a stored contract.
- **No card data in Odoo**: only the masked PAN (`**** 1234`) is stored, never the full number or the CVV.
- **Shopper texts follow the shop language**: the code carries English msgids and `i18n/it.po` ships the Italian text, so an Italian shop shows Italian and an English shop shows English. Other languages fall back to English.
- **Refunds from Odoo, no manual capture**: the refund button on a payment gives the money back through `POST /operations/{operationId}/refunds`, addressed to the operation that took it — the CAPTURE when the terminal captures explicitly, the AUTHORIZATION when Nexi captures on its own (the HPP case) and reports the money in `orderStatus.capturedAmount`. Partial refunds are supported: before sending anything the module reads the order and the ceiling is what was captured **minus what was already given back**, so a refund made from the Nexi back office counts too and the same money cannot leave twice. An unreadable order means no refund at all, every request carries a derived `Idempotency-Key` (Nexi refuses a refund without it), and a child refund transaction is created and confirmed so the accounting follows. Nexi still swaps this module's state when it reports a reversal of its own: a `VOID`/`REFUND` that covers the whole capture — or whose amount cannot be read — never closes as paid (`cancel`, "payment was reversed"), while a partial refund leaves the transaction `done`. Manual capture is not supported.

## Install

1. Copy the `payment_nexi` folder into the Odoo addons path.
2. Restart Odoo and install **Nexi XPay Web** from Apps.
3. Go to *Payment Providers → Nexi XPay Web* and fill in the fields (see [Configuration](#configuration)).
4. Publish the provider.
5. Make sure a payment method line linked to the provider exists (*Accounting → Configuration → Payment Methods*), otherwise Odoo does not create the transaction.

```bash
cp -r payment_nexi /path/to/odoo/addons/
# restart Odoo, then install "Nexi XPay Web" from Apps
```

## Usage

1. Set the provider to **Test** with the Nexi sandbox key.
2. Buy a product, choose Nexi and pay with one of the test cards published by Nexi (e.g. `4999340261977289`, expiry `12/30`, CVV `663`: fake sandbox data).
3. On the test 3DS page choose *AUTHENTICATION SUCCESSFUL*.
4. The transaction must end up `done` with `Nexi OK: EXECUTED`.

Notes:

- Use **Check methods on Nexi** after configuring a terminal to store which of the seven methods that terminal really supports.
- PayPal Pay in 3 requires an order of at least €30 (Nexi limit).
- The Embedded card fields are Nexi iframes: inner border, height and width cannot be customized, and the mode requires HTTPS on a domain reachable by Nexi.
- Real-payment coverage: the strict rules above (required currency, order-total-first amounts) are validated against mocked gateway answers. Before relying on a method in production, capture one real sandbox `GET /orders/{ref}` per method (card + each wallet/APM) — with `capturedAmount`, without it, and in decimal format — and store it under `tests/fixtures/<method>.json`. A method that provably omits the currency gets an explicit per-method exception, never a global relaxation.

## Requirements

- Odoo 18 with the `payment`, `website` and `website_sale` modules (the module's `depends`).
- Python package `requests` (external dependency).
- A Nexi XPay Web terminal with its `X-Api-Key` (the test keys are the ones published by Nexi in the XPay documentation — never commit them to the repository).
- Currency **EUR**: Nexi rejects the others, and the currency of the **checkout** (i.e. the website pricelist) must be EUR. The company currency can be anything: a USD company that sells in EUR works, a USD-priced website does not (see [Currency](#currency)).
- A **public URL** for Embedded mode: Nexi does not accept `localhost`.

## Configuration

| Field | What to enter |
|---|---|
| `X-Api-Key` | XPay Web terminal key |
| Environment | Test or Production |
| Nexi URL (test/production) | Endpoint `…/psp/api/v1/orders/hpp` |
| Checkout mode | **Hosted Page** or **Embedded (Build v3)** |
| Shop public base | Empty = `web.base.url`. The public https domain on port 443, e.g. `https://shop.example.com` (needed for the return URLs and for Build). An explicit `:443` is dropped |
| Preselected method | Empty = all, or e.g. `GOOGLEPAY` |
| OneClick | Creates and reuses a contract for saved cards (Hosted Page) |
| Check methods on Nexi | Tests the terminal and stores the result **for this provider only** |

Cards are per terminal: a contract created on one Nexi provider is not offered on another one.

> **The URL must be the full `/orders/hpp` endpoint, trailing slash or not.** With the bare
> base (`…/psp/api/v1`) Nexi answers an HTML "Page not found", and because that is not the JSON
> the module expects, every payment method fails at once with `Nexi error. Try again.` — a
> configuration slip that looks like a broken checkout. The test and production fields are
> separate: switching *Environment* to Production uses the production URL, so a URL filled only
> for test leaves a live shop unable to create orders.

### Currency

Nexi only accepts **EUR**, so the module declares EUR as its only supported currency (`_get_supported_currencies`). Odoo picks the currency of a payment from the **order**, which takes it from the **pricelist** of the website: that is the currency that has to be EUR.

- Company currency USD + website pricelist EUR → works: the order is in EUR and Nexi is offered.
- Website pricelist USD (or any non-EUR pricelist) → Nexi is **not offered at checkout at all**. Odoo filters the providers by currency, so there is no error to read: the row simply is not there. Forcing a transaction in another currency (scripts, direct calls) stops with `Nexi supports EUR only.` — the module never sends a non-EUR amount to Nexi.

There is no automatic conversion: a USD order is not converted to EUR at payment time. To take Nexi payments, set a EUR pricelist on the website (*Website → Configuration → Settings → Shop → Pricelist*, or the pricelist on the site record): the prices are then computed in EUR like for any other currency.

Behind a reverse proxy or load balancer, Odoo must see the real client address: set `proxy_mode = True` in `odoo.conf` and let the proxy sanitize `X-Forwarded-For` (Odoo 18 trusts the first entry with no allowlist). Otherwise all Nexi notifications share one rate-limit bucket per worker and a busy shop can starve the others with legitimate `429`s.

The public base used for the return URLs is decided by two settings and by nothing else: the *Shop public base* field, or `web.base.url` when that field is empty. The request `Host` header never decides it. (A direct call that passes its own `base_url` — tests, internal code — is accepted only when its host is already one of the site's.) It must be an **https** address on the merchant's own domain, served on **port 443**: write `https://shop.example.com`, not `https://shop.example.com:8443`. The base decides where the per-transaction return token `tok` is sent, so a base that is not certainly the shop's own public https address stops the payment before Nexi is called:

- `http`, an address with a userinfo (`https://user@…`) or an unparsable one → *Nexi needs a public HTTPS URL: set the Shop public base (or web.base.url) to the shop https address.*
- localhost, `127.0.0.1`, `::1`, `*.localhost` → the same message (a tunnel to a local Odoo is not a public shop).
- a valid https public address on any port other than 443 → *Nexi needs the shop public base to be served on port 443. (got :8443)*, naming the port actually configured.

An explicit `:443` is accepted and dropped, so `https://shop.example.com:443` and `https://shop.example.com` build the same return URLs. Behind a reverse proxy or a sidecar on a high port, the public side still has to end on 443 (the proxy listens on 443 and forwards to the internal port): the base is what the browser is sent back to, so it is the address the customer can reach, not the one Odoo listens on.

## How it works

Every transaction carries a random code (`tok`): without the right code the public routes answer "not found" without touching Nexi or the payment. On JSON routes the code travels in the `X-Nexi-Token` header (the query string remains for Nexi return URLs and old links), and the Build page sends `Referrer-Policy: no-referrer`; strip `tok` from reverse-proxy access logs. The JSON write routes validate the session CSRF token explicitly, because Odoo 18 does not enforce `csrf=True` on the JSON dispatcher. The order to verify is decided by the transaction, never by the caller; the Nexi response must refer to the same order, and the amount is compared in cents. Nexi data (`contractId`, sessions, masked PAN) is written by the system only — external writes via RPC are rejected. Saved cards are visible to the owner **and to the other contacts of the same company** (the contract belongs to the commercial partner). Nexi notifications are counted per transaction, browser returns per IP; only generic messages reach the browser, details stay in the server logs.

```
payment_nexi/
├── __init__.py                     # installation hook
├── __manifest__.py                 # version, depends, data files
├── controllers/main.py             # Nexi return + Build routes
├── data/payment_method_data.xml    # payment methods (Nexi-only codes; shared ones come from the core)
├── i18n/it.po                      # Italian translation (English msgids in the code)
├── models/
│   ├── payment_provider.py         # fields, API calls, URLs
│   ├── payment_method_nexi.py      # methods visible at checkout
│   ├── payment_nexi_method_availability.py  # methods per terminal
│   ├── nexi_verdict.py             # outcome policy, no Odoo imports
│   └── payment_transaction.py      # order creation, outcome, OneClick
├── security/ir.model.access.csv
├── static/description/             # marketplace card, icon and checkout.png
├── tests/                          # Odoo tests + standalone tests
└── views/payment_nexi_templates.xml
```

## Docs

- [LICENSE](LICENSE)
- [GLOSSARY.md](GLOSSARY.md) — the words the module uses for its domain
- [__manifest__.py](__manifest__.py) — version, `depends`, data files
- [controllers/main.py](controllers/main.py) — Nexi return and Build routes
- [models/payment_provider.py](models/payment_provider.py) — provider fields and API calls
- [models/nexi_verdict.py](models/nexi_verdict.py) — outcome policy (no Odoo imports)
- [models/payment_transaction.py](models/payment_transaction.py) — order creation, outcome check, OneClick
- [views/payment_nexi_templates.xml](views/payment_nexi_templates.xml) — checkout templates
- [security/ir.model.access.csv](security/ir.model.access.csv) — access rights

## Contributing

```bash
# Pure logic, no Odoo: domains, outcome, limits, session
python3 -m unittest discover -s tests/standalone -t .

# With Odoo: install the module in a test database
odoo -d nexi_test -i payment_nexi --test-enable --test-tags /payment_nexi --stop-after-init
```

The Odoo suite covers the outcome with `AUTHORIZATION` + `CAPTURE`, the pending authorization, the amount mismatch, the decimal and summed amounts, the reconciliation cron (including a `draft` with a started order and a `pending` already post-processed), the transient-error and currency rules, the per-terminal method visibility, the provider row order, the Build redirect form, the install hook with inactive core methods and the currency/method defaults.

## License

LGPL-3 — see [LICENSE](LICENSE).
