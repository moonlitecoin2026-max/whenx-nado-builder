# Development status

Reviewed **21 December 2026**. This is a dated engineering snapshot, not an independent smart-contract security certificate.

| Component | Implementation | Public/operational status |
|---|---|---|
| WHENX frontend | Implemented | Public website available |
| NADO public market terminal | Implemented | Live, read-only |
| NADO activity quests | Implemented | Live; verified NADO fills earn Lifetime XP |
| Activity verification / duplicate prevention | Implemented and tested | Live on whenx.live; no production XP is awarded by this showcase |
| XP crediting | Implemented | Live on Ink; counts activity after 26 November 2026, 13:17 UTC |
| XP spending / Fusion | Implemented gates | Not active |
| Forecaster collection | Deployed | Public mint not open |
| Registered WHENX Builder ID | Integration adapter prepared | Application submitted; awaiting NADO's decision |
| Order submission through WHENX | Not publicly enabled | Users trade on NADO's own app |
| Builder fees / claiming | Approval-dependent integration | Not enabled or claimed |

Screenshots show the public interface without a connected wallet. They do not represent an authenticated user's history.

## Open work

- Obtain builder registration and confirm the current integration requirements.
- Complete and review the authenticated order path before separate activation.
- Open public mint, Fusion and XP spending, each after its own review.

The public demo has a smaller scope: credential-free market reads, offline appendix encoding and labelled fixture deduplication.
