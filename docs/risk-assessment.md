# ShopSphere — Risk Assessment

## 1. Purpose

This document identifies and prioritizes risks associated with the ShopSphere application.

The purpose of risk assessment is to ensure that testing effort is concentrated on functionality where failure could have the greatest impact.

The risk assessment will guide:

- Test coverage
- Test case priority
- Automation priority
- Security testing
- Regression testing
- Exploratory testing

---

# 2. Risk Assessment Method

Risk is calculated using:

```text
Risk Score = Probability × Impact
```

## Probability

| Score | Description   |
| ----: | ------------- |
|     1 | Very unlikely |
|     2 | Unlikely      |
|     3 | Possible      |
|     4 | Likely        |
|     5 | Very likely   |

## Impact

| Score | Description |
| ----: | ----------- |
|     1 | Negligible  |
|     2 | Minor       |
|     3 | Moderate    |
|     4 | Major       |
|     5 | Critical    |

---

# 3. Risk Levels

| Score | Risk Level | Testing Approach                                      |
| ----: | ---------- | ----------------------------------------------------- |
|   1–4 | Low        | Basic functional coverage                             |
|   5–9 | Medium     | Functional + negative testing                         |
| 10–16 | High       | Extensive functional + automation                     |
| 17–25 | Critical   | Highest priority + security + automation + regression |

---

# 4. Risk Register

| Risk ID  | Area           | Risk                                                               | Probability | Impact | Score | Level    |
| -------- | -------------- | ------------------------------------------------------------------ | ----------: | -----: | ----: | -------- |
| RISK-001 | Authentication | Users may be unable to authenticate correctly                      |           3 |      5 |    15 | High     |
| RISK-002 | Authentication | Invalid credentials may be accepted                                |           2 |      5 |    10 | High     |
| RISK-003 | Authorization  | Normal users may access admin functionality                        |           4 |      5 |    20 | Critical |
| RISK-004 | Authorization  | Admin APIs may be accessible to unauthorized users                 |           4 |      5 |    20 | Critical |
| RISK-005 | Cart           | Unauthorized users may access cart data                            |           3 |      5 |    15 | High     |
| RISK-006 | Cart           | Users may access another user's cart                               |           3 |      5 |    15 | High     |
| RISK-007 | Cart           | Invalid quantities may be accepted                                 |           3 |      4 |    12 | High     |
| RISK-008 | Cart           | Cart quantity may exceed available stock                           |           4 |      5 |    20 | Critical |
| RISK-009 | Checkout       | Invalid checkout information may create an order                   |           3 |      5 |    15 | High     |
| RISK-010 | Checkout       | Failed checkout may create inconsistent state                      |           3 |      5 |    15 | High     |
| RISK-011 | Orders         | Users may access another user's orders                             |           3 |      5 |    15 | High     |
| RISK-012 | Orders         | Invalid order data may be accepted                                 |           3 |      5 |    15 | High     |
| RISK-013 | Products       | Invalid product IDs may not be handled correctly                   |           3 |      3 |     9 | Medium   |
| RISK-014 | Products       | Product search/filtering may return incorrect results              |           3 |      3 |     9 | Medium   |
| RISK-015 | API            | APIs may return incorrect HTTP status codes                        |           3 |      4 |    12 | High     |
| RISK-016 | API            | APIs may expose sensitive information                              |           2 |      5 |    10 | High     |
| RISK-017 | Registration   | Duplicate accounts may be created                                  |           3 |      4 |    12 | High     |
| RISK-018 | Registration   | Invalid registration data may be accepted                          |           3 |      4 |    12 | High     |
| RISK-019 | Accessibility  | Critical workflows may be inaccessible to keyboard users           |           3 |      3 |     9 | Medium   |
| RISK-020 | Responsive UI  | Critical workflows may break on mobile                             |           3 |      3 |     9 | Medium   |
| RISK-021 | Orders         | Checkout may not correctly reflect cart contents                   |           4 |      5 |    20 | Critical |
| RISK-022 | Authentication | UI authentication and API authentication may behave inconsistently |           4 |      5 |    20 | Critical |
| RISK-023 | Admin          | Administrative product operations may not persist correctly        |           3 |      4 |    12 | High     |
| RISK-024 | Admin          | Administrative order operations may not persist correctly          |           3 |      4 |    12 | High     |
