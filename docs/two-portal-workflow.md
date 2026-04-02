# Two Portal Workflow (Client Portal + Admin Portal)

**Generated:** 2026-02-20

## 1) Client Portal Workflow (customer side)

1. User opens `/`, then goes to `/register` or `/login`.
2. After login, client loads onboarding profile from `/onboarding/me`.
3. Client checks next step from `/onboarding/next-step`.
4. Onboarding step progression follows: `ENTITY_INFO` -> `CDD` -> `WAIT_REVIEW` -> `EDD` (if required) -> `COMPLETED`.
5. If rejected or expired, flow goes to `REINITIATE` and user resubmits CDD/EDD.
6. Trading routes (`/deposit`, `/swap`, `/withdraw`) are gated until `complianceStatus = ACTIVE`.
7. Deposit flow: customer submits deposit, then waits for payin confirmation and backend orchestration updates.
8. Swap flow: customer gets rate, creates quote, submits swap with `quoteId`, waits for async terminal state.
9. Withdraw flow: customer submits withdraw request, then waits for compliance + payout progression and final state.
10. Customer monitors results in `/transactions`, `/wallet`, and `/overview`.

## 2) Admin Portal Workflow (operations/compliance side)

1. Admin logs in at `/admin/login`, or activates invite at `/admin/activate?token=...`.
2. Session and RBAC permissions are loaded from `/auth/me` and enforced by route guards.
3. Platform Members workflow: create member (`INACTIVE`) -> issue invite link (24h TTL) -> activate account -> `ACTIVE`.
4. Role catalog and permission explanation stay in Role Management page (separate from Platform Members page).
5. Customer onboarding review is handled in compliance CDD/EDD pages.
6. Transaction ops are handled in deposit/withdraw/swap/internal transaction pages.
7. Treasury ops are handled in wallets, payins, payouts, and internal funds pages.
8. Compliance evidence pages (Tx Evidence, KYT Cases, Travel Rule Cases) are evidence-only.
9. Approval/reject authority stays on transaction action pages, not on case pages.
10. Alerts workflow: `NEW` -> `ASSIGNED` -> `IN_REVIEW` -> terminal (`ESCALATED`/`RESOLVED`/`FALSE_POSITIVE`).
11. Incidents workflow: `NEW` -> `ASSIGNED` -> `INVESTIGATING` -> `RESOLVED` -> `CLOSED` (or `FALSE_POSITIVE`).
12. Escalating alert to incident is atomic: alert set to `ESCALATED` + incident created + link created in one transaction.
13. Audit Logs page provides No-first retrieval and evidence package export.

## 3) Cross-Portal Handoff (how they connect)

1. Customer initiates onboarding and transactions in Client Portal.
2. Admin monitors/reviews/acts in Admin Portal according to RBAC permissions.
3. Backend orchestrators update statuses, accounting, compliance evidence, and audit logs.
4. Customer sees status convergence back in Client Portal pages.

## Reference route groups

- Client: `/overview` `/wallet` `/deposit` `/swap` `/withdraw` `/transactions` `/profile` `/verification`
- Admin: `/dashboard/*` `/exchange/*` `/ledger/*` `/clearing/*`
