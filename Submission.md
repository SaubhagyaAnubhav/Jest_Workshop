# Jest Workshop Submission

## Student Details
- Name: Saubhagya Anubhav
- Roll Number: 2024-B-16092006A
- GitHub Username: SaubhagyaAnubhav

---

## Tests Written

List each test you wrote and briefly explain **what bug or regression it prevents**.

### 1. Test Name: No Coupon Case
**What it protects against:**  
Ensures the function does not apply any discount by default
Verifies that when no coupon is provided, the subtotal is returned as-is

---

### 2. Test Name: SAVE10 Coupon Applies 10% Discount (Max 100)
**What it protects against:**  
Confirms percentage-based discount logic
Ensures the maximum discount cap (₹100) is enforced
---

### 3. Test Name: FLAT50 Boundary Case
**What it protects against:**  
Ensures the final amount never goes below 0
Tests a boundary condition where discount > subtotal
---

### 4. Test Name: Invalid Subtotal Throws Error
**What it protects against:**  
Validates input sanitization
Ensures invalid numeric inputs are rejected explicitly
---

### 5. Test Name: Case-Insensitive Coupon
**What it protects against:**  
Ensures coupons are case-insensitive
Improves user experience
---

## CI Pipeline (if implemented)
- Did CI pass successfully? (Yes)
- GitHub Actions Run URL:
https://github.com/SaubhagyaAnubhav/Jest_Workshop/actions

---

## Reflection (1–2 lines)
What is **one thing** you understood better about testing or CI after this workshop?
Good tests explain what the code should do, and CI makes sure it always keeps that promise.
