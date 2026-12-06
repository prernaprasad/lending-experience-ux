# Pay later, three ways: the customer experience layer

`index.html` is a single, standalone interactive page (open it in any browser). It is the experience-layer companion to `../lending-platform-overview`, which shows the origination engine. Here the lender is **Kitepay**, a fictional wallet and pay-later provider; every merchant, bank, processor, shopper, rate and identifier is fictional.

The page is a phone beside the platform: each frame the shopper sees on the left, and on the right every backend call, card-network message, event and rule that frame triggers. Click any call to read its headers, request and response; the rules tab shows each ruleset, its version, owner, the value tested and the threshold.

## Journeys

| Journey | Steps the shopper sees | What it shows underneath |
|---|---|---|
| **Online checkout** | Cart with "Pay in 4 / as low as" messaging → checkout with Kitepay Pay Later → Kitepay login → choose a plan → review (TILA box, schedule, autopay) → order placed | Merchant eligibility (status, contract, MCC, chargeback ratio, amount range), cart rules, session risk, consumer presentment (residency, age, account limitations, KYC, past due, open loans, sanctions), soft pull, decision, offer pricing, acceptance, bank routing, capture, booking with Harbor State Bank, first installment, merchant settlement T+1 |
| **Apply in Kitepay** (direct) | Kitepay app home with borrowing entry points (Pay in 4, Pay monthly, Pay in store, Kitepay Credit Card) → product page with rates and credit-check disclosure → prefilled application (income, housing, SSN) → approved or declined → accept and activate → ready to use from the wallet | Presentment and product availability (state, CARD Act age), disclosures, identity verification (CIP: name/DOB/SSN, address, phone tenure, synthetic ID, sanctions), application fraud, soft pull (hard for the card), product-specific credit policy (score floor, PD, debt-to-income, ability to pay), spending-power line or revolving card account at Ridgeline National Bank, virtual and physical card issuance, wallet |
| **Card to go, online** | Get approved in the app for an amount → choose a plan → review → single-use virtual card → pay at any store's normal card form → order placed | Card on a Ridgeline BIN that works at any merchant: single use, active 48 hours, capped at exactly the approved amount, restricted-category backstop, expiry job scheduled. ISO 8583 0100/0110 path merchant → acquirer → network → issuer processor → Kitepay just-in-time auth webhook, clearing (1240), booking on cleared amount, card close, settlement, interchange |
| **Card to go, in store** | Same approval and card → add to Apple Wallet → tap at the terminal → plan started | In-app push provisioning, network token service, issuer token decision (green path), DPAN vs card number, contactless authorization with EMV cryptogram and detokenization, Kitepay JIT auth, clearing and booking |

## Scenarios to try

- **Online checkout, merchant**: Alder & Ash Home (eligible), Coastline Gadgets (chargeback ratio 1.84% > 1.00%: pay later never rendered), Lucky Star Gaming (MCC 7995 restricted).
- **Apply in Kitepay, product**: Pay in 4, Pay monthly, Pay in store, Kitepay Credit Card. Sam O. is approved for Pay in 4 and Pay in store but declined for Pay monthly and the card (no established credit file); Riley C. is declined; Marco V. never sees the entry points.
- **Card to go (online or in store)**: used within 48 hours (approved, loan books), total with tax above the approved amount (declined, ISO 51), restricted category (declined, ISO 57), never used (after 48 hours the card expires, the wallet token is deleted, the loan is voided, nothing owed).
- **Shopper**: Dana R. (every plan), Sam O. (thin file: Pay in 4 only, up to $600; try $1,200 for a counter), Riley C. (credit decline, adverse action queued), Marco V. (account hold: offer never shown).
- **Amount**: $49 (Pay in 4 only), $199, $499, $1,200 (24-month plan appears), $3,000 (Pay in 4 out of range).

Below the stage: offer presentment drawn to scale with the pricing grid, the message path for the chosen journey, a three-rail comparison (integration, message format, when the loan books, how the merchant is paid, fees, refunds, failure handling), the full rules catalog with owners, the run's event stream, and where the money goes.

Keyboard: left and right arrows step through the journey.

## Publishing on GitHub Pages

`index.html` is a complete standalone page, so there is no build step. `.github/workflows/pages.yml` publishes it on every push to `main`.

1. In the repository: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. Push any change (or open **Actions → Publish to GitHub Pages → Run workflow**).
3. The page is then at `https://<your-username>.github.io/<repository-name>/`. A GitHub Pages site is public.
