# Payback Time — Business Logic Vulnerability

## 1. Overview

| Field | Details |
|---|---|
| Application | OWASP Juice Shop |
| Challenge | Payback Time |
| Vulnerability Category | Business Logic Vulnerability |
| Testing Tool | Burp Suite Community Edition |
| Environment | Local VirtualBox lab |
| Result | Successfully reproduced |

This report documents the successful exploitation of the Payback Time challenge in OWASP Juice Shop.

The vulnerability allows an attacker to manipulate the quantity of a product during the checkout process by submitting a negative value.

## 2. Description

The Payback Time challenge demonstrates a business logic vulnerability related to insufficient server-side validation of product quantities.

During the checkout process, it was possible to intercept the purchase request using Burp Suite and modify the product quantity from a positive value to a negative value.

The application accepted the modified request, resulting in an unexpected positive balance for the user.

This behavior demonstrates that the application does not properly validate the quantity submitted during the purchase process.

## 3. Laboratory Environment

The assessment was performed in an isolated local laboratory.

| Component | Configuration |
|---|---|
| Attacking machine | Kali Linux |
| Kali IP | 192.168.50.20 |
| Target machine | Ubuntu Linux |
| Ubuntu IP | 192.168.50.10 |
| Target application | OWASP Juice Shop |
| Application URL | http://192.168.50.10:3000 |
| Virtualization | Oracle VirtualBox |
| Network | LAB-OWASP (Internal Network) |

## 4. Tools Used

- Burp Suite Community Edition.
- Mozilla Firefox.
- OWASP Juice Shop.
- Kali Linux.
- Oracle VirtualBox.

## 5. Testing Methodology

The following steps were performed to reproduce the vulnerability:

1. Accessed the OWASP Juice Shop application from the Kali Linux machine.
2. Added Apple Juice to the shopping basket.
3. Started the checkout process.
4. Enabled the Intercept function in Burp Suite Proxy.
5. Intercepted the purchase request before it was completed.
6. Modified the Apple Juice quantity from `3` to `-1000`.
7. Forwarded the modified request using Burp Suite.
8. Observed the application's response and the resulting account balance.

The application accepted the negative quantity instead of rejecting the request.

## 6. Observed Result

After forwarding the modified purchase request, OWASP Juice Shop processed the transaction and generated a positive balance for the user.

This confirmed that the application accepted an invalid product quantity during checkout.

The Payback Time challenge was successfully completed.

## 7. Security Impact

In a real-world application, this type of vulnerability could potentially allow attackers to manipulate purchase transactions and obtain unauthorized financial benefits.

Potential impacts include:

- Unauthorized account credits.
- Financial losses for the business.
- Manipulation of shopping cart transactions.
- Abuse of checkout and payment workflows.
- Inconsistencies in order and financial records.

The actual impact would depend on how the application processes transactions and validates payments.

## 8. Root Cause

The underlying issue is insufficient server-side validation of product quantities during the checkout process.

The application accepts a negative quantity without enforcing the expected business rules.

Security-sensitive values must be validated on the server, regardless of client-side validation or interface restrictions.

## 9. Recommended Remediation

Recommended security improvements include:

1. **Server-side validation:** Reject zero and negative product quantities.
2. **Input validation:** Enforce valid numeric values and acceptable quantity ranges.
3. **Business logic enforcement:** Ensure that purchase quantities comply with the application's business rules.
4. **Server-side price calculation:** Calculate order totals on the server instead of trusting client-controlled values.
5. **Transaction integrity:** Validate the complete purchase before processing or confirming an order.
6. **Security testing:** Add automated tests for negative quantities, zero quantities, and unexpected input values.

## 10. Evidence

The following screenshots can be included as supporting evidence:

- **Evidence 1:** Burp Suite intercepting the original purchase request.
- **Evidence 2:** Modified request showing the negative quantity (`-1000`).
- **Evidence 3:** Forwarded request and application response.
- **Evidence 4:** Positive balance displayed after the transaction.

All screenshots must be reviewed before publication. Session cookies, JWTs, authorization headers, and other sensitive information must be hidden.

## 11. Conclusion

The Payback Time challenge demonstrated how insufficient validation of business logic can compromise the integrity of an e-commerce transaction.

By intercepting and modifying a purchase request with Burp Suite, it was possible to submit a negative product quantity and generate an unexpected positive balance.

This assessment highlights the importance of enforcing business rules and validating all transaction data on the server side.

**Assessment status:** Successfully reproduced in an isolated OWASP Juice Shop laboratory.
