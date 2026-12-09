# Test & Submission Note (TASK-FSD-04)

## Five Test Examples (Dummy Data)
1. **Addition (Ordinary Case):**
   - Inputs: `24` and `6` → Clicked **Add (+)**
   - Output: `24 + 6 = 30`
2. **Subtraction (Ordinary Case):**
   - Inputs: `24` and `6` → Clicked **Subtract (−)**
   - Output: `24 − 6 = 18`
3. **Multiplication (Ordinary Case):**
   - Inputs: `24` and `6` → Clicked **Multiply (×)**
   - Output: `24 × 6 = 144`
4. **Division (Ordinary Case):**
   - Inputs: `24` and `6` → Clicked **Divide (÷)**
   - Output: `24 ÷ 6 = 4`
5. **Invalid / Boundary Cases (Division by Zero & Blank/Non-Numeric Input):**
   - **Division by Zero:** Inputs `24` and `0` → Clicked **Divide (÷)** → Output: `Error: Cannot divide by zero.`
   - **Blank / Non-Numeric Input:** Left second input blank `""` or typed `"abc"` → Clicked **Add (+)** → Output: `Error: Please enter both numbers before calculating.` / `Error: Both inputs must be valid numbers.`

## What I Changed
- Implemented four standalone functions (`add`, `subtract`, `multiply`, and `divide`) in `app.js` and connected each to its respective operation button.
- Added `readNumericInputs()` to trim input values, reject blank or non-numeric strings (`!Number.isFinite(...)`), and guard `divide(a, b)` against `b === 0` before rendering results.

## One Thing I Learned
- Using `type="text"` with `inputmode="decimal"` and explicit `trim()` + `Number.isFinite()` validation prevents browser quirks where non-numeric characters silently evaluate to an empty string or `NaN`, allowing clear user-facing error messages.
