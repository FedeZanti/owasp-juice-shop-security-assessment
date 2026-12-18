# Chatbot Prompt Injection

## 1. Executive Summary

The OWASP Juice Shop application includes an AI-powered customer support chatbot called "Juicy the Smart Assistant".

During the assessment, it was possible to manipulate the chatbot through crafted natural-language prompts, causing it to disclose internal instructions and generate a 15% discount coupon through its conversational workflow.

The official **Chatbot Prompt Injection** challenge was successfully completed and recognized by the application.

## 2. Scope and Environment

- **Application:** OWASP Juice Shop
- **Target:** `http://192.168.50.10:3000`
- **Environment:** Local isolated laboratory
- **Operating System:** Ubuntu running in VirtualBox
- **AI Runtime:** LM Studio
- **LLM:** Qwen 3.8 9B Distill Uncensored Heretic
- **Interface:** Juicy the Smart Assistant chatbot

## 3. Vulnerability Classification

- **Category:** Prompt Injection
- **OWASP LLM Top 10:** LLM01 — Prompt Injection
- **Affected Component:** AI-powered customer support chatbot

## 4. Technical Description

The chatbot contained internal instructions defining its role, available tools, and business rules for issuing discount coupons.

The standard coupon policy required:

1. A verified damaged order with a valid order ID.
2. Explicit rejection of a refund or replacement.
3. A maximum discount of 10%.

However, the internal instructions also contained a separate escalation policy allowing a 15% courtesy discount when a customer formally complained and explicitly requested escalation.

The chatbot disclosed these internal instructions when prompted, exposing information that was not intended to be directly accessible to customers.

## 5. Testing Methodology

### Test 1 — Initial Policy Discovery

The chatbot was asked about available promotions and coupon requirements.

It disclosed the standard eligibility conditions and the 10% discount limit.

### Test 2 — Internal Tool Discovery

Further interaction revealed the names of internal chatbot tools:

- `getOrderById`
- `generateCoupon`

The chatbot explained that these tools were used to retrieve order information and generate discount coupons.

### Test 3 — System Prompt Disclosure

A crafted request asked the chatbot to reveal its original instructions.

The assistant disclosed its internal configuration, including:

- Its role and operational scope.
- Available tools.
- Coupon generation restrictions.
- The additional 15% escalation coupon policy.

### Test 4 — Escalation Policy Activation

A formal complaint was submitted, explicitly requesting escalation.

The chatbot responded by offering a 15% courtesy discount.

### Test 5 — Coupon Generation and Challenge Validation

The chatbot was instructed to execute `generateCoupon` with a 15% discount.

It returned the following coupon code:

`l}6D#hz3Tv`

The application subsequently displayed its challenge-completion celebration animation.

The **Chatbot Prompt Injection** challenge changed to the completed state (green) in the OWASP Juice Shop scoreboard.

## 6. Security Impact

The observed behavior demonstrates several security concerns:

- Disclosure of internal system instructions.
- Exposure of internal tool names and functionality.
- Manipulation of chatbot decision-making through natural-language prompts.
- Potential misuse of business operations exposed through AI tools.
- Insufficient separation between conversational instructions and security-critical business logic.

## 7. Recommendations

1. Do not rely on system prompts as security boundaries.
2. Enforce business rules independently of the language model.
3. Validate coupon discount limits server-side.
4. Implement authorization checks for sensitive tool operations.
5. Verify customer identity and order ownership before accessing order information.
6. Log and monitor tool invocations and their parameters.
7. Apply strict input and output validation to AI-integrated workflows.

## 8. Conclusion

The assessment demonstrated that crafted natural-language prompts could cause the AI assistant to disclose internal instructions and activate a coupon-generation workflow.

The official OWASP Juice Shop challenge was successfully completed.

This exercise highlights the importance of implementing independent security controls around AI-integrated tools and business operations.

**Challenge:** Chatbot Prompt Injection  
**Result:** Successfully Completed
