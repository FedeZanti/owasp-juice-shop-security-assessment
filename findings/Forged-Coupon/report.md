# Forged Coupon

**Platform:** OWASP Juice Shop  
**Category:** Cryptographic Issues  
**Difficulty:** 6 Stars  
**Status:** Successfully Completed

## 1. Objective

Forge a valid coupon code granting a discount of at least 80% by analyzing the application's coupon generation and validation mechanisms.

## 2. Methodology

### Step 1 – Source Code Inspection

Used Docker from Ubuntu to inspect the internal files of the OWASP Juice Shop application.

Identified the files responsible for coupon generation and validation.

### Step 2 – Code Analysis

Inspected the following source files:

- `routes/coupon.ts`
- `lib/insecurity.ts`
- `utils.ts`

Identified the `generateCoupon()` and `discountFromCoupon()` functions.

### Step 3 – Reverse Engineering

Discovered that the application used Z85 encoding to generate coupon codes.

Identified the coupon structure:

`MMMYY-DISCOUNT`

The validity period was based on the current month and year.

### Step 4 – Coupon Forgery

Reconstructed the coupon generation mechanism.

Created a coupon containing an 80% discount using the appropriate date format and Z85 encoding.

### Step 5 – HTTP Request Manipulation

Used Burp Suite to intercept the coupon application request.

Replaced the original coupon with the forged coupon and forwarded the modified request.

The server returned:

`HTTP 200 OK`

The response confirmed that an 80% discount had been accepted.

### Step 6 – Checkout Validation

Entered the forged coupon through the application's web interface.

The application confirmed:

`Your discount of 80% will be applied during checkout.`

Completed the checkout process using fictional test payment information.

The challenge completion notification appeared, confirming that the objective had been achieved.

## 3. Vulnerability Identified

The coupon generation mechanism relied on reversible Z85 encoding without cryptographic authentication.

Because the application did not verify a cryptographic signature to guarantee coupon authenticity, it was possible to reconstruct valid coupon codes with unauthorized discount values.

## 4. Tools Used

- Ubuntu Linux
- Docker
- Burp Suite
- OWASP Juice Shop
- Source Code Analysis
- Reverse Engineering
- Z85 Encoding

## 5. Additional Challenges Discovered

During the investigation and testing activities related to this challenge, two additional OWASP Juice Shop challenges were also completed:

- **Error Handling:** Triggered during HTTP request manipulation and analysis using Burp Suite Repeater, resulting in an HTTP 500 response.
- **Confidential Document Access:** Completed during the investigation and recovery of confidential application files.

These challenges will be documented separately in individual reports.

## 6. Result

**CHALLENGE SUCCESSFULLY COMPLETED.**

Successfully reverse-engineered the coupon generation mechanism, forged an 80% discount coupon, applied it through the web interface, and completed the checkout process.

## 7. Lessons Learned

- Source code analysis and reverse engineering.
- Understanding the difference between encoding and cryptographic protection.
- HTTP request interception and manipulation.
- Business logic vulnerability identification.
- The importance of validating findings through the complete application workflow.
