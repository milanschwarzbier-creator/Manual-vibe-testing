# TechShop Sprint 1: Test Summary Report

| | |
|---|---|
| **Project** | TECH (TechShop Online Store) |
| **Sprint** | TECH Sprint 1 (currently in *future* state, not started in Jira) |
| **Report date** | 23 December 2026 |
| **Source** | Jira project TECH, queried on the report date |
| **Environment** | Chrome (latest stable), local HTML file |
| **Recommendation** | **NO-GO** |

---

## 1. Executive Summary

Test design for Sprint 1 is complete, but test execution has barely started and the application is not ready for release.

- **42 test case Tasks** are logged (TECH-1 to TECH-42). Only **3 are Done (7.1%)**, 3 are In Progress and 36 are not started.
- **19 bugs** are logged (TECH-43 to TECH-61) and **all 19 are open**. None has been resolved.
- **2 are Critical** (TECH-53, TECH-57): discounts are calculated at one-tenth of their value, and "Proceed to Checkout" does nothing, so the purchase journey cannot be completed through the UI.
- **7 are High**, which covers login security, quantity validation, cart totals and checkout validation.
- The Sprint 1 Definition of Done is **not met** on either defect criterion (see section 6).

---

## 2. Execution Summary

### 2.1 Test case status

Jira holds no Passed, Failed or Blocked status or label. Labels carry the feature name only, and workflow statuses are To Do, In Progress and Done. Execution is therefore reported by workflow status.

| Status | Count | % of 42 |
|---|---|---|
| Done (executed) | 3 | 7.1% |
| In Progress | 3 | 7.1% |
| To Do (not executed) | 36 | 85.7% |
| **Total** | **42** | **100%** |

| Result | Count |
|---|---|
| Passed | Not recorded |
| Failed | Not recorded |
| Blocked | Not recorded |
| Not executed | 36 |

**Pass rate: cannot be calculated.** A Done status does not say whether a test passed or failed. The only measurable figure is the **execution completion rate of 7.1%** (3 of 42).

### 2.2 By feature

| Feature (label) | Tasks | Done | In Progress | To Do |
|---|---|---|---|---|
| Login | 5 | 2 (TECH-4, 5) | 1 (TECH-1) | 2 (TECH-2, 3) |
| Product-Catalog | 9 | 0 | 0 | 9 |
| Shopping-Cart | 14 | 0 | 0 | 14 |
| Checkout | 14 | 1 (TECH-36) | 2 (TECH-37, 41) | 11 |
| **Total** | **42** | **3** | **3** | **36** |

### 2.3 Tests that cannot run as written

These are not marked Blocked in Jira, but known conditions prevent normal execution:

- **TECH-11, TECH-12** need an Out of Stock product, and the build has no such flag.
- **TECH-27** needs a cart total of exactly $10.00, and the cheapest product costs more.
- **TECH-29 to TECH-42 (14 tests)** depend on the checkout page, which is unreachable through the UI because of TECH-57. They can only run via a console workaround.

### 2.4 Data quality note

**TECH-4** ("Password field masks input") is marked Done, yet bug **TECH-45** reports the password is not masked. If TECH-4 was executed, it should have failed. Its result should be recorded and reviewed.

---

## 3. Defect Summary by Severity

Jira priority "Highest" is reported as Critical.

| Priority | Count | Open | Resolved |
|---|---|---|---|
| Critical (Highest) | 2 | 2 | 0 |
| High | 7 | 7 | 0 |
| Medium | 3 | 3 | 0 |
| Low | 7 | 7 | 0 |
| **Total** | **19** | **19** | **0** |

### 3.1 Resolved bugs

None.

### 3.2 Open bugs

| Ticket | Priority | Summary |
|---|---|---|
| TECH-53 | Critical | Discount calculated at one-tenth of advertised value (divides by 1000) |
| TECH-57 | Critical | "Proceed to Checkout" does nothing, checkout unreachable |
| TECH-45 | High | Login password field does not mask input |
| TECH-46 | High | Login accepts empty or invalid credentials |
| TECH-54 | High | Quantity accepts zero, negative and decimal values |
| TECH-55 | High | Empty quantity produces NaN in badge and totals |
| TECH-56 | High | Cart summary stale after removing an item |
| TECH-59 | High | Checkout has no validation; order succeeds with blank fields |
| TECH-60 | High | Confirmation lacks order details; cart not cleared |
| TECH-48 | Medium | Credentials exposed on login page and differ from the specified account |
| TECH-49 | Medium | Headphones and USB-C Hub images fail to load |
| TECH-58 | Medium | Checkout order summary always empty |
| TECH-43 | Low | Page title is "Untitled" |
| TECH-44 | Low | Favicon returns 404 |
| TECH-47 | Low | "Browse as Guest" button has low contrast |
| TECH-50 | Low | Headphones image missing alt text |
| TECH-51 | Low | Keyboard and Webcam photos do not match products |
| TECH-52 | Low | Keyboard description overflows its card |
| TECH-61 | Low | Scroll position persists between pages |

Note: the bugs are in the project backlog, not in TECH Sprint 1 (42 issues are in the sprint, all test Tasks). They are included here because the Definition of Done applies to all bugs found during testing.

---

## 4. Outstanding Risks from Open Bugs

| Risk | Linked bugs | Impact |
|---|---|---|
| **Purchase journey cannot be completed** | TECH-57 | The core sprint goal (end-to-end customer purchase) is unreachable. Checkout, confirmation and all downstream tests are untestable through the UI. |
| **Customers see and are charged wrong prices** | TECH-53 | Every discount is wrong by a factor of 10 in the catalog and the cart. Revenue and trust risk, and it affects the $10.00 minimum-order rule. |
| **Authentication is ineffective** | TECH-45, TECH-46, TECH-48 | Anyone can sign in with no credentials, passwords are visible on screen, and credentials are published on the page. |
| **Corrupt cart values** | TECH-54, TECH-55, TECH-56 | Negative totals (for example $-105.71), `NaN` values and stale summaries can reach checkout. |
| **Invalid orders accepted** | TECH-59, TECH-60 | Orders pass with blank or invalid data, with no reference number, items or total on the confirmation page, and the cart is not cleared. |
| **Unknown quality of untested areas** | n/a | 36 of 42 tests have not been run, so further defects are likely. |
| **Weak visual and accessibility quality** | TECH-47, TECH-49, TECH-50, TECH-51, TECH-52 | Broken and mismatched images and poor contrast reduce credibility but do not block purchase. |

**Not yet logged in Jira:** one accessibility finding (checkout labels without `for` attributes and non-focusable navbar controls), plus items awaiting a scope decision: mobile cart clipping, cart not surviving a page reload, and missing logout and search features. Mobile layout is out of scope for Sprint 1.

---

## 5. Entry/Exit Criteria Check

| Criterion (Definition of Done) | Status |
|---|---|
| All acceptance criteria pass in manual testing | **Not met.** 3 of 42 tests executed, and results are not recorded. |
| Critical and High bugs logged in Jira | Met for bugs found so far. |
| Test cases logged in Jira under TECH | Met (42 Tasks). |
| No Priority 1 (Critical) bugs open at sprint close | **Not met.** 2 open (TECH-53, TECH-57). |
| No more than two Priority 2 (High) bugs open, with written developer acknowledgement | **Not met.** 7 open, with no acknowledgement recorded. |

---

## 6. Go / No-Go Recommendation

### **NO-GO**

**Rationale**

1. **Critical bugs are open.** The Definition of Done allows none at sprint close, and both Critical bugs hit core functionality: pricing and checkout access.
2. **Too many High bugs.** Seven are open against a limit of two, and none has developer acknowledgement.
3. **The sprint goal is not achievable yet.** A customer cannot complete a purchase through the UI.
4. **Testing is incomplete.** Only 7.1% of tests are Done, and 85.7% have not started, so the true defect count is unknown. Pass and fail results are not recorded for any test.
5. **Security is inadequate.** Login can be bypassed, which alone would block release.

**Conditions to move to Go**

1. Fix and verify TECH-53 and TECH-57.
2. Fix the High bugs (TECH-45, 46, 54, 55, 56, 59, 60), or reduce open High bugs to two or fewer with written developer acknowledgement.
3. Regression-test the cart and totals after the discount fix, since the cart recalculates discounts separately from the catalog.
4. Execute the remaining 39 tests and record Pass, Fail or Blocked on each (for example with a result label or a custom field).
5. Resolve the test-data gaps for TECH-11, TECH-12 and TECH-27 (an Out of Stock product, and a cart at exactly $10.00).
6. Review the result of TECH-4 against TECH-45.
7. Re-run this report once the above is complete.
