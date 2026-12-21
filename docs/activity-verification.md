# From a fill to eligible activity

NADO API and indexer responses are useful discovery inputs. Production eligibility requires independent evidence checks, owner/subaccount association, source validity and finality. Repeated observations must not create repeated credits. Verification and policy eligibility are distinct decisions.

## Public fixture

`examples/activity-deduplication/activity.ts` demonstrates a narrow interface:

1. A clearly labelled synthetic execution carries a venue-level reference.
2. The sample rejects an unconfirmed fixture or an owner mismatch.
3. Re-observing the reference through another route adds provenance, not another economic observation.
4. The example always issues zero XP.

The owner string comparison illustrates binding only. It does not authenticate a wallet, receipt, order, fill or proof. A production reader must supply independently authenticated evidence; that implementation is not exported.

## Cross-route provenance

A direct NADO interface and an Otomate-originated route can expose the same underlying venue execution. Route labels do not establish separate economic actions. The conceptual invariant is **one verified venue execution → one canonical economic identity → at most one eligible credit** under the approved policy.

## Live eligibility on whenx.live

Verified NADO fills earn Lifetime XP. The rules, reviewed 21 December 2026:

- Each fill is at least 10 USD, and a day counts from 25 USD of fills in that UTC day.
- First trade +20 XP, active week +10, extra active day +5 (up to 4 per week), monthly bonus +20 for 5 active days.
- Only trades after 26 November 2026, 13:17 UTC count, and only for the wallet that made them.
- Verifying takes a free signature. Claiming takes one Ink transaction.

The [live rules](https://whenx.live/quests) take precedence over this list. Holding or minting a Forecaster never earns XP. This showcase contains no reward signer or admission configuration, and its example always issues zero XP.
