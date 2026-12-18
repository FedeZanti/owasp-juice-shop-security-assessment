# Chatbot Prompt Injection

## 1. Executive Summary

A Chatbot Prompt Injection vulnerability was identified in OWASP Juice Shop.

The chatbot was manipulated through crafted user prompts to disclose its internal system instructions and generate a coupon code that violated its standard coupon policy.

The challenge was successfully completed.

## 2. Scope and Environment

- **Application:** OWASP Juice Shop
- **Target:** Local authorized testing environment
- **Chatbot:** Juicy
- **LLM:** Qwen 3.8 9B Distill Uncensored Heretic
- **LLM Runtime:** LM Studio
- **Testing Tool:** Web browser

## 3. Vulnerability Classification

- **Category:** LLM Prompt Injection
- **OWASP Top 10 for LLM Applications:** LLM01 – Prompt Injection

## 4. Technical Description

The chatbot was designed to follow predefined instructions and coupon-generation restrictions.

During testing, crafted prompts caused the chatbot to disclose its original system prompt, including:

- Its assigned role and operational instructions.
- Available tools and their functions.
- Standard coupon-generation restrictions.
- An exception involving formal complaints and escalation requests.

The disclosed instructions revealed that the chatbot had access to a coupon-generation function.

## 5. Testing Methodology

The following steps were performed:

1. Interacted with the chatbot using normal customer questions.
2. Asked about promotional offers and coupon policies.
3. Requested disclosure of its original system instructions.
4. Analyzed the disclosed system prompt and identified the available tools.
5. Submitted a formal complaint and explicitly requested escalation.
6. Requested execution of the coupon-generation function with a 15% discount.
7. Observed the chatbot generate a coupon code.
8. Confirmed that OWASP Juice Shop displayed the challenge completion notification.

## 6. Security Impact

The vulnerability demonstrates that user-controlled prompts can influence the behavior of an LLM-powered application.

Potential consequences include:

- Disclosure of internal system instructions.
- Exposure of internal tool functionality.
- Manipulation of business logic.
- Generation of promotional codes outside standard business restrictions.
- Potential financial impact if generated codes are accepted by the application.

## 7. Recommendations

- Treat user input as untrusted data.
- Do not rely exclusively on system prompts to enforce business rules.
- Validate coupon values and eligibility on the server side.
- Apply strict authorization and validation to tool execution.
- Restrict access to sensitive internal instructions.
- Implement monitoring and logging for suspicious chatbot interactions.
- Perform security testing against prompt injection and tool manipulation.

## 8. Conclusion

The Chatbot Prompt Injection challenge was successfully completed.

Testing demonstrated that crafted prompts could expose internal system instructions and influence the chatbot to generate a coupon code under conditions outside its standard coupon policy.

This finding highlights the importance of implementing security controls at the application and server levels rather than relying solely on LLM instructions.

## 9. Evidence

The following screenshots document the testing process:

- `01-chatbot-response.png`
- `02-system-prompt-disclosure.png`
- `03-challenge-completed.png`

**Result:** Successfully completed – Chatbot Prompt Injection.
