---
weight: 220
title: "Fiat Settlement"
description: ""
icon: "article"
draft: false
toc: true
---


This document specifies the fiat settlement path: the path on which a merchant's Acquirer is settled in its local currency through a Liquidity Provider, while the customer pays USDT on-chain. It covers the inter-party protocol, the money movements, the settlement guarantee, and the failure handling. It is written for leaders, product managers, and architects across the four participants (t-0, the Acquirer, the Issuer, and the LP). The alternative mode, in which the Acquirer is settled in USDT on-chain, is out of scope here except for a single contrast that clarifies the boundary.

Throughout, message identifiers (for example `7 PaymentAuthorized`) are the names and numbers used in [How It Works](/docs/payments/how-it-works/).

---

## 1. What the fiat path is

The fiat settlement path is the configuration in which an Acquirer is settled in its merchants' local currency rather than in USDT. The customer always pays in USDT on-chain; the path differs only in how the Acquirer receives value. Settlement mode is fixed per Acquirer at onboarding by whether the Acquirer is associated with a Liquidity Provider: an Acquirer with an associated LP is settled in fiat through that LP, an Acquirer without one is settled in USDT on-chain. Each fiat Acquirer is served by exactly one LP, fixed at onboarding.

The Issuer always settles in USDT. In the fiat path the USDT it settles does not go to the Acquirer; it goes to the LP, and the LP delivers local fiat to the Acquirer over bank rails. The fiat path therefore has two settlement legs:

- The Issuer settles USDT to the LP (`9 SettlementSent`).
- The LP settles local fiat to the Acquirer (`10 FiatSettlementSent`, `11 SettlementInitiated`, `12 SettlementReceived`).

In the normal order these run in that sequence: the Issuer's USDT reaches the LP, then the LP pays the Acquirer. The contract does not make the Acquirer's settlement depend on the Issuer's USDT, however. The intent reaches its settled state on the Acquirer's confirmation of fiat receipt (`12`) alone, independent of the Issuer's USDT settlement (`9`). That independence is what lets the LP, when it chooses, deliver fiat to the Acquirer before the Issuer's USDT has arrived. That case, the LP fronting the fiat, is the exception, not the normal sequence; the same rule handles it.

For contrast, in the USDT path the Issuer settles USDT directly to the Acquirer's wallet and that single leg is the settlement; there is no LP and no fiat leg. Everything below concerns the fiat path.

---

## 2. Participants

| Participant | Role in the fiat path |
|---|---|
| **Customer** | Pays USDT on-chain from a non-custodial wallet to the one-time deposit address shown in the QR. |
| **Merchant** | Prices the sale in local currency and accepts payment through its Acquirer. Carries no protocol role beyond starting the sale. |
| **POS** | Renders the QR from the payment URI the Issuer produced, without modification, and talks only to the Acquirer. |
| **Acquirer** | Owns the merchant relationship. Requests a quote, opens the payment intent, relays authorization to the merchant, and confirms to t-0 when the LP's fiat lands. Holds no USDT and runs no FX desk. |
| **t-0** | Routes messages between adjacent parties, owns the payment intent and its state, and is the source of truth for intent state and on-chain settlement verification. Maintains the book of the LP's standing quotes and answers the Acquirer's quote requests from it. Holds no funds. |
| **Issuer** | Allocates the one-time deposit addresses, produces the payment URIs, watches the blockchain, screens the customer (KYT), reports the deposit outcome (authorized or unprocessable), and settles in USDT on-chain. In the fiat path its USDT settles to the LP's wallet. Remains the obligor for every authorized sale. |
| **Liquidity Provider (LP)** | Publishes standing FX quotes into t-0's book and refreshes them by publishing new quotes. On each authorized fiat sale where it accepts the execution it is bound to the quote's locked rate, delivers the local fiat to the Acquirer over bank rails, and reports it to t-0. It is the Acquirer's payer, not its obligor. |

Messages travel only between adjacent parties: POS to Acquirer, Acquirer to t-0, t-0 to Issuer, and t-0 to LP. The Acquirer never talks to the Issuer or the LP directly. The customer's USDT transfer to the deposit address and the LP's fiat transfer to the Acquirer are real money movements, on-chain and over bank rails respectively, not protocol messages.

---

## 3. End-to-end flow

The diagram traces one fiat sale from quote to settlement, in the normal order. The numbers are the contract's message identifiers. A worked example runs alongside the prose: an 80,000 COP sale priced from a standing quote at 4,000 COP per USDT, without fees. Section 4 explains [the fees](#fees).

```mermaid
sequenceDiagram
    participant C as Customer
    participant POS as POS
    participant ACQ as Acquirer
    participant T0 as t-0
    participant ISS as Issuer
    participant BC as Blockchain
    participant LP as Liquidity Provider

    Note over LP,T0: Before any sale: standing quotes
    LP->>T0: 1 PublishQuote (fxRate, expiresAt)

    Note over ACQ,T0: Opening the payment intent
    ACQ->>T0: 3 GetPaymentQuote (localCurrency, localAmount)
    T0-->>ACQ: quoteId, settlementAmount, fxRate, expiresAt
    ACQ->>T0: 4 CreatePaymentIntent (paymentRef, idempotencyKey, quoteId, local)
    T0->>ISS: 5 CreatePaymentInstructions (amountUsdt, expiresAt, fiatSplit)
    ISS-->>T0: depositOptions, expiresAt
    T0-->>ACQ: paymentIntentId, depositOptions, expiresAt
    POS->>C: display the QR (paymentUri unchanged)

    Note over C,BC: The customer pays
    C->>BC: USDT transfer to the deposit address
    BC-->>ISS: transfer observed, KYT cleared
    ISS->>T0: 6 PaymentReceived (authorized)
    T0->>ACQ: 7 PaymentAuthorized
    T0->>LP: 8 ExecuteQuote (executionId → Accepted or Rejected)

    Note over ISS,LP: Issuer settles USDT to the LP (does not gate the intent)
    ISS->>BC: USDT to the LP wallet (batch within 15 min)
    ISS->>T0: 9 SettlementSent
    T0->>BC: verify on-chain

    Note over ACQ,LP: LP settles fiat to the Acquirer (this settles the intent)
    LP->>ACQ: local fiat via bank rails
    LP->>T0: 10 FiatSettlementSent (bankTransferRef)
    T0->>ACQ: 11 SettlementInitiated (fiatSettlementId)
    ACQ->>T0: 12 SettlementReceived
```

### Standing quotes (`1 PublishQuote`)

The LP publishes standing FX quotes into t-0's book on its own initiative, each a locked `fxRate` (units of local currency per 1 USDT) and a validity window. A standing quote is immutable and reusable: any number of sales may price against it while it stands. The LP refreshes pricing by publishing new quotes alongside earlier ones. A currency the LP is not currently quoting is unavailable, since each Acquirer's quotes come from its single LP. In the worked example the LP's quote prices COP at 4,000 COP per USDT.

### Opening the payment intent (`3`, `4`, `5`)

**`3 GetPaymentQuote`.** Before a sale the Acquirer asks t-0 for a quote, passing the local currency and the local amount. t-0 answers from the book with a `quoteId`, the indicative `settlementAmount`, the `fxRate`, and the quote's expiry, with no per-sale interaction with the LP. For the 80,000 COP sale, t-0 returns 20.00 USDT at 4,000 COP per USDT.

**`4 CreatePaymentIntent`.** The Acquirer opens the payment intent, passing its own `paymentRef`, an `idempotencyKey` (the retry identity for this call, unique per Acquirer), and its `amount`, denominated in fiat (`local`: a `LocalAmount` with currency and value) or in USDt (`settlement`). The `quoteId` is optional: if omitted, t-0 resolves the freshest standing quote for the payment's currency. The worked example uses `local` denomination. t-0 reads the currency and rate from the quote and derives the USDT the customer will pay as `settlementAmount = round(localAmount / fxRate)`, to two decimal places, half-up. When the Acquirer supplies a USDt `settlement` figure, the quote's rate still fixes the conversion and the response's `fiat` block carries the derived `quoteId`, `fxRate`, and `local` amount. Accepting the intent locks that rate for this intent; a later change to the quote does not affect it. t-0 declines the intent if the quote no longer stands, or if the quote's remaining validity is too short to guarantee the rate can be locked with the LP at authorization. For the worked example, `settlementAmount = round(80,000 / 4,000) = 20.00 USDT`.

**`5 CreatePaymentInstructions`.** Inline, t-0 asks the Issuer to prepare the payment, passing the `amountUsdt` and an absolute expiry (a 60 to 120 second window on t-0's clock). t-0 also passes `fiatSplit`, the division of `amountUsdt` into the LP amount, the t-0 fee and the Issuer fee. The Issuer reserves a one-time deposit address per supported chain, builds the chain-native payment URI for each, and returns the `depositOptions` (one per chain, each with the deposit address, the `paymentUri`, and the USDt `tokenContract`) together with the expiry. A one-time address per intent means every incoming transfer maps to exactly one sale. t-0 returns the `paymentIntentId`, the `depositOptions`, and the expiry to the Acquirer; the POS renders the Issuer's `paymentUri` without modification.

### The customer pays (`6`, `7`, `8`)

**The customer pays.** The customer scans the QR and transfers exactly the quoted USDT (20.00 USDT) on-chain to the deposit address. The Issuer observes the transfer, completes KYT screening, and recognizes the payment. It may recognize a valid payment before full on-chain confirmation, accepting the on-chain risk from that point.

**`6 PaymentReceived` and `7 PaymentAuthorized`.** The Issuer reports the deposit to t-0 (`6`) with an `outcome`: `authorized` or `unprocessable`. On `authorized`, t-0 requires the credited amount to equal the intent's `settlementAmount` exactly, then sends `7 PaymentAuthorized` to the Acquirer, which tells the merchant the sale is approved and releases the goods. From the moment t-0 transmits authorization, the Issuer is obligated to settle the sale. On `unprocessable`, the intent moves to FAILED and the Acquirer receives `16 PaymentFailed` with the `disposition` (returned to sender or retained by the Issuer).

**`8 ExecuteQuote`.** At authorization t-0 also sends the LP `8 ExecuteQuote`, minting a per-sale `executionId`. The LP returns **Accepted** or **Rejected**: Accepted creates the LP's firm per-sale obligation at the locked rate; Rejected leaves the intent authorized for manual handling (the Acquirer holds an authorized payment, but the fiat leg does not proceed through the standing-quote path). This step exists because the quote's validity (about 5 minutes) is shorter than the settlement batch cadence (within 15 minutes): executing the quote converts the locked rate into a firm LP obligation that survives until settlement runs.

### Settlement, in the normal order (`9`, then `10` to `12`)

**`9 SettlementSent` (Issuer to LP).** On its settlement batch, within about 15 minutes of authorization, the Issuer sends the LP amounts of the sales on-chain to the LP's registered wallet, withholds the fees, and reports the transfer through `9 SettlementSent`. t-0 verifies the transfer on-chain against the registered wallet and amount. This leg settles the Issuer's USDT obligation to the LP for the executions it covers. It is tracked separately from the intent and never changes the intent's state. A single `9` may cover executions for several Acquirers that LP serves. In the worked example the Issuer sends 20.00 USDT.

**`10`, `11`, `12` (LP to Acquirer).** Bound by the execution, the LP delivers the local fiat to the Acquirer over bank rails and reports it through `10 FiatSettlementSent`, naming its `bankTransferRef` and the executions it covers. t-0 validates the report against the executions it created at `8` (a single Acquirer, matching currency, an amount equal to the sum of the covered executions' net local amounts, and the Acquirer's registered bank destination), mints a `fiatSettlementId`, and pre-notifies the Acquirer through `11 SettlementInitiated`, naming the LP, the bank transfer reference to expect, and the list of payment intents the transfer clears — one in this worked example, several when the LP batches multiple authorized sales into a single transfer — which the Acquirer maps to its own `paymentRef`s to split the one bank credit back into individual sales. Because a bank transfer cannot be verified on-chain, the intent reaches its settled state only when the Acquirer confirms the funds landed, through `12 SettlementReceived` with the matching amount. The Acquirer's `12` is the terminal event of the fiat path; there is no `13 SettlementCompleted` in the fiat path (that message belongs to the USDT path). For the worked example the LP delivers 80,000 COP and the Acquirer confirms 80,000 COP.

**Ordering.** The two legs are independent. In the normal order, as above, the Issuer's USDT reaches the LP (`9`) before the LP pays the Acquirer (`10` to `12`). Because the intent's settlement depends only on the Acquirer's confirmation (`12`) and not on the Issuer's USDT (`9`), the LP may also pay the Acquirer before the Issuer's USDT arrives. That fronting case is the exception, and the same rule (settle on `12`, independent of `9`) resolves it without special handling.

### Worked figures

| Quantity | Value | Where it is set or checked |
|---|---|---|
| `localAmount` | 80,000 COP | the merchant's bill, passed on `4` |
| `fxRate` | 4,000 COP per 1 USDT | locked from the standing quote at `4` |
| `settlementAmount` | 20.00 USDT | t-0 derives `round(80,000 / 4,000)` at `4` |
| Customer payment | 20.00 USDT | exactly `settlementAmount`, on-chain; `6` enforces equality |
| LP to Acquirer | 80,000 COP | the fiat leg; reported on `10`, confirmed on `12` |
| Issuer to LP | 20.00 USDT | the USDT leg; reported on `9`, verified on-chain |

### Intent lifecycle

t-0 tracks each intent through a small set of states, each marked by a message:

- **OPEN.** The intent is created (`4`) and the QR is live; no valid payment yet.
- **AWAITING_FIAT.** On authorization (`7`) the intent is authorized and, in the fiat path, awaits the LP's fiat; t-0 fires `8` at the same point.
- **SETTLED.** The Acquirer confirms fiat receipt (`12`). Terminal.
- **FAILED.** The Issuer will not process the deposit; the funds follow the `disposition`; t-0 sends `16 PaymentFailed` to the Acquirer. Terminal.
- **EXPIRED.** The QR window passes on t-0's clock with no valid payment. Terminal.

The Issuer's USDT settlement to the LP (`9`) is not one of these states and never moves the intent between them.

---

## 4. Money and liability model

**Denomination.** The Acquirer opens the intent with an `amount` that is either `local` (a fiat figure plus currency) or `settlement` (a USDt figure). In the common case the merchant prices the sale in its own currency and the Acquirer passes the fiat `local`. When the Acquirer supplies a USDt `settlement` figure, t-0 derives the local amount from it at the locked rate and returns both in the response's `fiat` block. The quote's locked FX rate is the only conversion in play: t-0 applies it to derive the exact USDT the customer pays (`settlementAmount = round(localAmount / fxRate)`, two decimals, half-up), and the net local amount the LP owes the Acquirer.

### Fees

The Issuer withholds the fees. It sends the LP the USDT without them, and the LP pays the Acquirer the local currency for that USDT. t-0 computes every amount at `4`, and the intent keeps them. The Issuer can compute the USDT amounts too and compare.

| Amount | Formula |
|---|---|
| Total fee | max(round(`settlementAmount` × total fee rate), total fee minimum) |
| Issuer fee: the part of the total fee the Issuer keeps | max(round(`settlementAmount` × Issuer fee rate), Issuer fee minimum) |
| t-0 fee: the part the Issuer owes t-0 | total fee − Issuer fee |
| LP amount: the USDT the Issuer sends the LP | `settlementAmount` − total fee |
| Net local amount: what the LP pays the Acquirer | round(LP amount × `fxRate` × (1 − LP fee rate)) |

t-0 rounds USDT half-up to two decimals and the net local amount half-up to the currency's minor units. When no fee applies, the net local amount equals the sale's local amount.

The customer pays the local amount converted at the locked rate, and t-0 adds no fee to it. The LP fee is a charge outside the LP's rate; the customer pays any charge the LP puts inside the rate. The Issuer pays the t-0 fee to t-0 outside this protocol.

### Money movements and liability

**Money movements.** Three transfers occur, in order:

1. The customer pays USDT once, on-chain, to the deposit address. This transfer is final and cannot be reversed.
2. The Issuer settles the LP amount in USDT to the LP's wallet (`9`), verified on-chain by t-0.
3. The LP delivers the net local amount to the Acquirer over bank rails (`10` to `12`). The Acquirer's onward payout to the merchant is outside this specification.

**Liability.** For an authorized sale the responsibilities are fixed and asymmetric:

- The Issuer is the obligor of last resort. Once t-0 transmits `7 PaymentAuthorized`, the Issuer has accepted the payment and must settle it, and that obligation is never passed back to the Acquirer.
- A chain reorg on the customer's payment, a rejected settlement batch, or a stuck reconciliation is the Issuer's on-chain or operational matter to resolve. It is never surfaced to the Acquirer or merchant as a reversal. Once authorized, a sale is not reversed.
- The Issuer's obligation is identical in both settlement modes. Settling USDT to the Acquirer's wallet or to an LP are two delivery paths for the same debt.
- The LP is the Acquirer's payer, not its obligor. It delivers the local fiat and knows the Acquirer as a payee, resolving the bank account from the Acquirer's identifier, but the underlying liability stays with the Issuer.
- The Acquirer reconciles against t-0, the single source of truth for intent state and settlement verification, never against the LP. The Issuer and the LP likewise reconcile against t-0, not against each other.
- The Issuer's USDT settlement to the LP (`9`) is a separate obligation between those two parties. It never gates the intent, and the LP, not the Acquirer, carries the Issuer-default risk on any fiat it has delivered ahead of the Issuer's USDT (the fronting case).

t-0 holds no funds. It owns intent state, verifies on-chain settlement, validates the LP's fiat reports against the obligations locked at `8`, and treats the Acquirer's confirmation (`12`) as the sole oracle for the bank leg.

---

## 5. Failure handling

**The customer does not pay, or pays late.** If the QR window passes on t-0's clock with no valid payment, t-0 transitions the intent to EXPIRED and notifies the Acquirer (`15 PaymentExpired`), and the POS drops the QR. The Issuer releases its deposit addresses on its own after `expiresAt`. t-0 rejects a transfer that lands after expiry as `INTENT_EXPIRED`, and the Issuer refunds it to the `senderAddress`. Nothing is owed.

**The Issuer will not process the deposit.** The Issuer reports `6 PaymentReceived` with an `unprocessable` outcome and a `disposition` — `RETURNED_TO_SENDER` (the Issuer returns the deposit to the customer's `senderAddress`) or `RETAINED_BY_ISSUER` (the Issuer keeps the deposit; the customer resolves it with the Issuer out of band). t-0 transitions the intent to FAILED and sends `16 PaymentFailed` to the Acquirer with the same `disposition`, so the merchant can tell the customer what to expect.

**The LP is slow to deliver fiat.** If the LP has not reported its fiat transfer (`10`) within the configured window after authorization, t-0 escalates to the LP. The intent stays in AWAITING_FIAT; the Acquirer is still owed, and the Issuer remains the obligor behind it.

**The Acquirer has not confirmed receipt.** A sale settles only on the Acquirer's `12`. If `12` does not arrive within the configured window after `11`, t-0 escalates to the Acquirer for a person to investigate. The intent stays in AWAITING_FIAT, and the obligation is never passed back to the Acquirer.

**The Issuer is slow to settle the LP.** If the Issuer's USDT settlement to the LP (`9`) is late or fails to verify, t-0 escalates to the Issuer. This is an obligation between the Issuer and the LP; it never affects the intent, which settles on `12` regardless.

**A report fails validation.** If an inbound report (a payment, a USDT settlement, a fiat settlement, or a receipt confirmation) carries a figure that does not reconcile, for example a fiat total that does not match the executions it claims to cover, or a destination that is not the Acquirer's registered account, t-0 rejects it with a reason code. Because the underlying money movement already happened, the sender resubmits under the same reference with corrected fields; the correction replaces the rejected report and does not create a second payment. A genuinely different money movement is reported under a new reference and reconciled out of band.

Two protocol-wide controls underpin these:

**Idempotent retries.** Asynchronous messages are delivered at least once. Every state-changing message carries a designated key; a repeat with the same key returns the original result and causes no further effect. A customer is never charged twice, the Acquirer is never paid twice for one sale, and a retry is never taken for a new sale.

**Independent verification.** t-0 verifies the Issuer's USDT settlement (`9`) on the blockchain, against the registered wallet and amount. It validates the LP's fiat report (`10`) against the obligations it locked at `8`. It treats the Acquirer's confirmation (`12`), from the only party that sees the bank funds arrive, as the oracle for the fiat leg. No single party's report settles a sale on its own.

---

## 6. Responsibilities

| Party | Responsibilities in the fiat path |
|---|---|
| **Acquirer** | Request the quote, open the payment intent on the local amount, pass the QR to the POS unchanged, relay authorization to the merchant, and confirm to t-0 when the LP's fiat lands. Holds no USDT and runs no FX desk. |
| **t-0** | Own the payment intent and its state, route messages between adjacent parties, maintain the book of the LP's standing quotes and answer quote requests, lock each sale's rate at intent creation and bind the LP to it at authorization, verify on-chain settlement, validate the LP's fiat reports, and serve as the single reconciliation point. |
| **Issuer** | Allocate one-time deposit addresses and produce the payment URIs, watch the blockchain, run KYT, report deposit outcomes (authorized or unprocessable), stand behind every authorized sale, and settle USDT on-chain to the LP's wallet. |
| **Liquidity Provider** | Publish and refresh standing FX quotes, accept or reject executions at the locked rate, deliver the local fiat to the Acquirer over bank rails on each accepted execution, and report each transfer to t-0. |

The merchant and the customer carry no protocol responsibilities. The merchant prices and starts the sale and waits for authorization; the customer scans and pays.

---

## 7. Glossary

**USDT.** The stablecoin the customer pays and the Issuer settles, pegged to the US dollar and transferred on-chain.

**Deposit address.** A one-time on-chain address the Issuer reserves for a single intent, so every transfer maps to exactly one sale.

**Standing quote.** An LP-published FX quote (a locked rate and a validity window) held in t-0's book and reusable by any number of sales while it stands.

**Rate lock.** Fixing a sale's FX rate when its intent is created (`4`), so later changes to the quote do not affect it.

**Execution.** The LP's firm per-sale obligation at the locked rate, created at authorization (`8`) and identified by an `executionId`.

**Authorization.** t-0's acceptance of the customer's payment (`7`), from which the Issuer is obligated to settle and the merchant can release goods.

**Settlement (fiat leg).** The local fiat reaching the Acquirer's bank account, confirmed by the Acquirer on `12`.

**Fronting.** The LP delivering the Acquirer's fiat before the Issuer's USDT settlement to the LP has arrived. The exception the independence rule handles without a special case.

**Reconciliation.** Each party checking its records against t-0, the single source of truth, rather than against each other.
