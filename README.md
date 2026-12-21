<p align="center"><img src="assets/whenx-logo.png" width="230" alt="WHENX Protocol"></p>

<h1 align="center">WHENX Protocol × NADO</h1>
<p align="center"><strong>Verified Activity. Evolving Identity. Protocol Participation.</strong></p>
<p align="center">Your wallet shows what you own. WHENX shows what you've done.</p>

![Integration overview](assets/diagrams/cover.svg)

WHENX is an onchain identity and activity protocol on **Ink**. Forecaster NFTs carry an evolving visual identity; eligible, verified activity contributes to wallet-linked Lifetime XP. The NADO integration connects live market discovery and real NADO trades with verifiable progression.

**NADO activity already counts on WHENX.** Verified NADO fills earn Lifetime XP on [whenx.live](https://whenx.live/quests), and the public NADO terminal shows live markets. Trading itself still happens on NADO's own app: orders through WHENX and builder fees are off until a WHENX Builder ID is issued. No NADO partnership, registration, endorsement, trading volume or user-growth claim is implied.

[Live product](https://whenx.live) · [NADO terminal](https://whenx.live/trade/nado) · [NADO quest](https://whenx.live/quests) · [Architecture](docs/architecture.md) · [Developer examples](docs/demo.md) · [Application](application/NADO_BUILDER_APPLICATION.md)

## What is live

| Area | Status, reviewed 21 December 2026 |
|---|---|
| NADO market terminal | **Live, read-only.** Market selection, public candles, depth and funding. |
| NADO activity quests | **Live.** Verified fills earn Lifetime XP. Free signature to verify, one Ink transaction to claim. |
| Activity verification | **Live.** Each trade is checked against Ink before credit, and the same trade is never counted twice. |
| Lifetime XP | **Live, recorded on Ink.** Belongs to the wallet and never resets. XP spending is not active. |
| Forecaster identities | **Deployed on Ink.** 5,000 identities with L1–L5 forms. Public mint is not open; Fusion is not live. |
| WHENX Builder ID | **Application submitted; awaiting NADO's decision.** No WHENX ID or approved fee rate is assumed. |
| Order execution / builder fees | **Not activated.** No order submission in this repository. |

See [status and limitations](docs/development-status.md) and [evidence scope](docs/evidence.md). Screenshots are actual interface captures from 21 December 2026.

## How NADO activity earns XP

| Activity | XP | How often |
|---|---|---|
| First trade | +20 | Once per wallet |
| Active week | +10 | Weekly, from Monday 00:00 UTC |
| Extra active day | +5 | Up to 4 per week |
| Monthly bonus | +20 | 5 active days in one month |

A day is active when fills that UTC day add up to at least 25 USD, each fill at least 10 USD. Only trades after 26 November 2026, 13:17 UTC count. Lifetime XP is a record of activity, not a token. The [live rules](https://whenx.live/quests) always take precedence over this table.

## Why NADO

WHENX gives Ink users a dedicated place to discover NADO markets and understand their own eligible activity. Forecaster identity and progression could provide recurring reasons to return, while builder attribution could identify order flow genuinely originating through the interface.

For NADO, the proposal is an additional ecosystem entry point and an inspectable integration. For users, it is convenient market access and a clearer activity history. For WHENX, it is a potential registered source of attribution and builder revenue. These are product benefits we intend to test—not forecasts of trading volume, retention or earnings.

## The integration, without blurred boundaries

![Integration architecture](assets/diagrams/architecture.svg)

**Live today:** public NADO data → read-only WHENX terminal. NADO fills made on nado.xyz → evidence validation → duplicate prevention → Lifetime XP on Ink.
**Needs a Builder ID:** user-approved orders from the WHENX terminal with registered attribution.
**Not live yet:** Fusion, XP spending and public mint.

Market observations are not executed trades. An indexer record alone is not an authenticated fill. A verified fill is not automatically an eligible XP credit. [Read the verification boundaries →](docs/activity-verification.md)

## One execution. One economic identity.

![Activity journey](assets/diagrams/activity.svg)

The same underlying NADO execution may be visible through more than one interface. WHENX retains route provenance without creating another award merely because an Otomate-originated action also appears in NADO data. Our isolated fixture demonstrates deduplication; it deliberately does not publish the production anti-abuse engine or issue XP.

## Real product, clearly labelled

| NADO market terminal: live public reads | NADO quest: live rules and rewards |
|---|---|
| ![WHENX NADO terminal](assets/screenshots/terminal-preview.jpg) | ![NADO quest with its rules](assets/screenshots/activity-preview.png) |

| Earn XP | Profile, no wallet connected |
|---|---|
| ![Earn XP page](assets/screenshots/quests-preview.jpg) | ![Profile page](assets/screenshots/dashboard-preview.jpg) |

| Forecaster, example identity | Mobile |
|---|---|
| ![Forecaster collection](assets/screenshots/forecaster-preview.jpg) | <img src="assets/screenshots/mobile-preview.jpg" width="300" alt="Earn XP on mobile"> |

Captures are dated and scoped in [the screenshot register](docs/screenshots.md). No personal account is connected. The Forecaster shown is an example, not anyone's NFT. Market prices are observations at capture time, not current quotes.

## Run the public examples

Node **22.19+**. No credentials or wallet required.

```sh
npm ci
npm test
npm run markets
npm run appendix
npm run demo
```

- `markets`: real public queries through the official `@nadohq/engine-client` package. It contacts NADO directly, never the WHENX backend.
- `appendix`: offline encoding with official SDK utilities. Configuration remains `WHENX_BUILDER_ID` / `WHENX_BUILDER_FEE_RATE`; no order is constructed or sent.
- `demo`: local conceptual journey with explicitly synthetic executions, duplicate detection and **zero XP issued**.

Examples are independent demonstration code. They do not contain a production verifier, signer, account connector or order submission service. [Exact commands and expected behavior →](docs/demo.md)

## Builder registration request

We would like NADO to evaluate WHENX for a registered Builder ID and confirm the current integration requirements, permitted attribution, fee bounds, quote/custody conventions and registration process. We will not borrow another interface's attribution or invent a fee rate.

[Builder integration proposal](docs/builder-integration.md) · [Application package](application/NADO_BUILDER_APPLICATION.md) · [Short introduction](application/NADO_OUTREACH_MESSAGE.md)

The application has been submitted and is awaiting NADO's decision. Any financial activation will follow only after registration and a separate review.

## Developer documentation

- [Architecture and trust boundaries](docs/architecture.md)
- [Activity verification and provenance](docs/activity-verification.md)
- [Builder appendix and registration](docs/builder-integration.md)
- [Current status and open work](docs/development-status.md)
- [Evidence and public references](docs/evidence.md)
- [Security and disclosure scope](SECURITY.md)

## Contact and licensing

Website: **[whenx.live](https://whenx.live)** · X: [@WhenXInk](https://x.com/WhenXInk) · Telegram: [t.me/whenxprotocol](https://t.me/whenxprotocol)

New demonstration code is MIT licensed. WHENX names, logos, original NFT artwork and product screenshots are excluded from that code licence; their inclusion does not grant a right to reuse or mint the collection. See [LICENSE](LICENSE) and [asset rights](assets/LICENSE.md).
