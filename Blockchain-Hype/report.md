# Blockchain Hype – Security Finding

**Platform:** OWASP Juice Shop  
**Category:** Security through Obscurity  
**Status:** Successfully Completed

## 1. Objective

Discover and access a hidden application route related to the Blockchain Hype challenge by investigating information exposed through the application's files and implementation.

## 2. Methodology

### Step 1 – File Discovery

Investigated files exposed by the OWASP Juice Shop application.

Identified and recovered the file:

`Announcement_Encrypted.md`

### Step 2 – File Analysis

Inspected the recovered file and investigated the application's file protection mechanism.

### Step 3 – Code Investigation

Analyzed the relevant application code to understand how the protected announcement was processed.

Investigated the compiled Python component associated with `encrypt.pyc` to understand the underlying mechanism.

### Step 4 – Hidden Route Discovery

Used the findings from the file and code analysis to identify a hidden application route:

`/#/tokensale-ico-ea`

### Step 5 – Challenge Validation

Accessed the discovered route through the application's web interface.

The OWASP Juice Shop Score Board confirmed successful completion of the Blockchain Hype challenge.

## 3. Security Issue Identified

The challenge demonstrates the risks of relying on obscurity as a security mechanism.

Hidden application routes and resources should not be considered protected merely because they are difficult to discover.

Sensitive functionality must be protected through proper authentication, authorization, and access-control mechanisms.

## 4. Tools and Techniques Used

- Ubuntu Linux
- OWASP Juice Shop
- Docker
- Linux command-line tools
- File analysis
- Python bytecode inspection
- Application route discovery
- Browser-based validation

## 5. Result

**CHALLENGE SUCCESSFULLY COMPLETED.**

Recovered and analyzed the encrypted announcement, investigated the application's implementation, discovered the hidden route, and accessed it successfully.

## 6. Lessons Learned

- Investigating exposed application resources.
- Analyzing application implementation details.
- Understanding the limitations of security through obscurity.
- Identifying hidden application routes.
- Validating findings through the application's interface.

## 7. Evidence

Screenshots documenting the technical investigation and challenge completion will be added after reproducing the procedure in the authorized laboratory environment.
