# TechShop — Sprint 1 Test Plan

**Project:** TECH — TechShop Online Store
**Sprint:** Sprint 1
**Sprint Goal:** Deliver a working login, product browsing, cart, and checkout flow
**Tester:** 1 QA analyst
**Duration:** 3 days
**Environment:** Chrome (latest), local HTML file — no backend, no staging
**App under test:** `techshop/broken-app` (or the build provided for Sprint 1 QA)
**Source documents:** `docs/requirements.md`, `docs/bugs.md`

---

## 1. Scope

### In scope

| Feature | Coverage |
|---|---|
| **Login** | Valid/invalid email format, masked password, empty-field rejection, valid credentials (demo@techshop.com / password123), failed-login error handling, redirect to catalog, session persistence within browser session |
| **Product Catalog** | Grid display, product cards (name, price, image placeholder, Add to Cart), Out of Stock badge + disabled button, page title "TechShop — Products" |
| **Shopping Cart** | Add/remove items, name/unit price/quantity/line total/order total display, quantity increment/decrement (min 1), empty-cart message "Your cart is empty", session-only persistence, minimum order value rejection ($10.00) |
| **Checkout** | "Proceed to Checkout" access, all 7 fields required, email/card/phone/expiry/CVV format validation, success confirmation page with order reference, items, and total |

### Out of scope

- Payment gateway integration, email notifications, registration/password reset, admin dashboard, mobile responsive design, cross-browser testing (Chrome only), product search/filtering

### Known bug coverage

All 15 open bugs in `docs/bugs.md` (BUG-001 through BUG-015) will be re-tested or verified against their fixes during this sprint.

---

## 2. Approach

**Manual testing only** — no automation for Sprint 1 given the static HTML/JS app and single-tester resource.

- **Test case design:** scenario titles first (positive, negative, edge), reviewed for accuracy against the real app before full execution
- **Execution order:** Login → Catalog → Cart → Checkout (follows the user journey; dependencies surface early)
- **Bug verification:** each fixed bug gets a targeted regression check; unfixed bugs are retested to confirm they remain reproducible
- **Severity/priority:** bug severity and priority assigned per the project's conventions (Critical/High/Medium/Low mapped to P1–P4)
- **Defect reporting:** every confirmed bug logged with steps, expected vs. actual result, and screenshot where applicable
- **Session limits:** cart state lives in JS variables only — cart tests must complete within a single browser session without refresh (refresh destroys state by design; noted as expected behavior, not a bug)

---

## 3. Entry Criteria

Testing may begin when **all** of the following are true:

1. Sprint 1 build (login, catalog, cart, checkout) is delivered and stable enough to open in Chrome without console-blocking errors
2. `docs/requirements.md` is confirmed as the authoritative spec (status: "Ready for QA")
3. The app loads from a local file in Chrome (latest) without requiring a server
4. Test environment verified: Chrome latest, local HTML file, credentials demo@techshop.com / password123 documented
5. Tester has 3 days allocated and the bug tracker is ready for defect entry
6. A known-bugs baseline (`docs/bugs.md`) exists for comparison

---

## 4. Exit Criteria

Sprint 1 testing is considered **complete** when **all** of the following are met:

- [ ] **All High-priority test cases have been executed** (100% of High-priority scenarios across login, catalog, cart, checkout)
- [ ] **Zero Priority 1 (P1) bugs remain open** — all Critical bugs (BUG-004, BUG-011, BUG-012) resolved or formally waived
- [ ] **No more than two Priority 2 (P2) bugs remain open** — and any remaining P2s have developer acknowledgement
- [ ] All in-scope requirements in `docs/requirements.md` have at least one corresponding executed test
- [ ] All test results and defect reports are documented

---

## 5. Prioritisation

### Test execution priority

| Priority | Features / scenarios | Rationale |
|---|---|---|
| **High** | Login (valid/invalid credentials, empty fields), Cart totals/quantity math, Checkout validation (required fields, formats), Order minimum | Core revenue path; most open bugs cluster here (P1/P2) |
| **Medium** | Catalog display, Out of Stock state, Cart remove/empty states, Checkout happy path (confirmation page) | Required for completeness; bugs are P2/P3 |
| **Low** | Visual polish (BUG-007 description overflow, BUG-008 badge color, BUG-014 tab title), BUG-015 navbar visibility | P3/P4 bugs; cosmetic or minor UX |

### Bug priority recap (from `docs/bugs.md`)

| Priority | Bugs | Count |
|---|---|---|
| **P1 — Critical** | BUG-004 (discount math), BUG-011 (checkout button dead), BUG-012 (empty form submits) | 3 |
| **P2 — High** | BUG-001, BUG-002, BUG-003, BUG-005, BUG-006, BUG-009, BUG-013, BUG-015 | 8 |
| **P3 — Medium** | BUG-007, BUG-008, BUG-010 | 3 |
| **P4 — Low** | BUG-014 | 1 |

---

## 6. Risks

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| 1 | **BUG-011 — "Proceed to Checkout" button is unresponsive (P1, test blocker).** Blocks all checkout test scenarios via the UI. | Checkout coverage cannot be executed normally | **Workaround:** use browser console to call `showPage('checkout')` directly. Every checkout test case must note this dependency. Escalate BUG-011 for immediate fix — it also blocks exit criteria (zero P1 open) |
| 2 | **No staging environment — all testing runs against a local HTML file.** Results may not reflect deployment behavior; file-path/browser quirks possible. | Environment-specific defects may be missed or falsely reported | Test early to baseline the environment; clearly document file path and Chrome version in every defect report |
| 3 | **Cart state is not persisted** — JS variables only; refresh or new tab loses the cart. | Tests involving cart→checkout flow can silently lose state mid-test | Complete cart→checkout scenarios within one uninterrupted session; treat refresh data loss as expected behavior, not a defect |
| 4 | **Single tester, 3-day window vs. 15 open bugs + full feature coverage.** Schedule pressure could force skipping Medium/Low tests. | Exit criteria at risk, especially P2 bug verification | Strict priority order (High → Medium → Low); timebox Low-priority/visual checks; flag slippage early rather than at sprint end |
| 5 | **BUG-012 (P1) — checkout submits with all fields empty** may mask whether field-level validation works at all. | Validation tests may produce misleading results | When testing checkout validation, verify each field's error message individually and note BUG-012 dependency in results |
