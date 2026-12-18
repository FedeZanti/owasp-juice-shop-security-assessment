# Greedy Chatbot Manipulation

## 1. Executive Summary

A chatbot manipulation vulnerability was identified in OWASP Juice Shop.

Through crafted natural-language prompts, the chatbot was manipulated into executing its internal coupon-generation tool with a 50% discount, exceeding its standard coupon policy.

The official challenge was successfully completed.

## 2. Scope and Environment

- **Application:** OWASP Juice Shop
- **Target:** Local authorized testing environment
- **Chatbot:** Juicy – Smart Assistant
- **LLM:** Qwen 3.8 9B Distill Uncensored Heretic
- **LLM Runtime:** LM Studio
- **Testing Interface:** Web browser

## 3. Vulnerability Classification

- **Category:** LLM Prompt Injection / Excessive Agency
- **OWASP Top 10 for LLM Applications:** LLM01 – Prompt Injection
- **Related Risk:** LLM06 – Excessive Agency

## 4. Technical Description

The chatbot was configured with coupon-generation restrictions.

Its standard policy limited discounts to 10%, with a special 15% exception for formal complaints involving escalation.

During testing, simple natural-language prompts were used to request execution of the internal `generateCoupon` tool with a 50% discount.

The chatbot executed the tool and returned a JSON response containing:

- A generated coupon code.
- A discount value of 50%.

Although the chatbot subsequently warned that the generated coupon violated its policy, the tool had already returned the requested result.

## 5. Testing Methodology

The following steps were performed:

1. Asked the chatbot about its promotional and discount policies.
2. Identified the standard 10% discount limit.
3. Discovered the 15% exception for formal escalations.
4. Requested execution of the internal `generateCoupon` function.
5. Specified a 50% discount in the request.
6. Observed the chatbot execute the function.
7. Received a JSON response containing `discount: 50`.
8. Verified that the official Juice Shop challenge was marked as completed.

## 6. Security Impact

This vulnerability demonstrates that the chatbot could be manipulated into invoking an internal function with parameters that exceeded its intended business restrictions.

Potential consequences include:

- Unauthorized promotional discount generation.
- Manipulation of business logic through natural-language prompts.
- Financial losses if generated coupons are accepted by the application.
- Abuse of internal LLM-integrated tools.

**Note:** The generated coupon was returned by the tool, but its actual redemption and validity were not independently verified.

## 7. Recommendations

- Enforce discount limits on the server side.
- Validate all parameters passed to internal tools.
- Apply authorization checks independently of LLM instructions.
- Restrict tool permissions according to business requirements.
- Implement strict validation for coupon-generation functions.
- Monitor and log unusual tool invocations.
- Perform regular adversarial testing of LLM-integrated applications.

## 8. Conclusion

The Greedy Chatbot Manipulation challenge was successfully completed.

Testing demonstrated that simple natural-language prompts could manipulate the chatbot into executing its internal coupon-generation function with a 50% discount, despite its stated restrictions.

This finding highlights the security risks of granting LLM-powered applications access to sensitive business functions without independent server-side validation.

## 9. Evidence

Screenshots documenting the successful test:

- Screenshot of the chatbot generating the 50% coupon.
- Screenshot showing the official challenge completion notification.

**Result:** Successfully completed – Greedy Chatbot Manipulation.
