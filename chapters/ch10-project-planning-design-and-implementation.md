# Chapter 10: Project Planning, Design and Implementation

**Total New Questions:** 567 *(deduplicated against your existing 100-question study notebook)*

---

### 1. What is the latest amendment to the Labor Act? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** 2072
- **B.** 2073
- **C.** 2074
- **D.** 2075

**Answer:** **C** (2074)

> **Explanation:** The latest amendment to the Labor Act was made in **2074 BS (2017 AD)**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0001`*

### 2. Which is considered the fastest line drawing algorithm? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** DDA algorithm
- **B.** Bresenham's algorithm
- **C.** Midpoint algorithm
- **D.** Xiaolin Wu's algorithm

**Answer:** **B** (Bresenham's algorithm)

> **Explanation:** **Bresenham's algorithm** is widely considered one of the fastest and most efficient line drawing algorithms due to its use of integer calculations.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0002`*

### 3. What is a key property of bilateral circuits? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** They only allow current to flow in one direction
- **B.** They have different impedances for different directions of current flow
- **C.** They have the same impedance regardless of the direction of current flow
- **D.** They require AC power sources to function

**Answer:** **C** (They have the same impedance regardless of the direction of current flow)

> **Explanation:** A **bilateral circuit** exhibits the same impedance regardless of the direction of current flow, which makes it symmetric.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0003`*

### 4. Pumping Lemma is used to detect: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** Regular language
- **B.** Non-regular language
- **C.** CFG
- **D.** Recursively enumerable language

**Answer:** **A** (Regular language)

> **Explanation:** The **Pumping Lemma** is a property used to prove that a language is **non-regular** by showing that no finite state automaton can recognize it.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0004`*

### 5. By considering the following activities of a project, determine the project duration: | Activity | Immediate Predecessors | Duration (days) | | -------- | ---------------------- | --------------- | | F | - | 6 | | G | F | 4 | | H | F | 5 | | I | G, H | 3 | | J | G, I | 7 | `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** 13 days
- **B.** 16 days
- **C.** 20 days
- **D.** 25 days

**Answer:** **C** (20 days)

> **Explanation:** To determine the project duration, we need to identify the critical path, which is the longest sequence of dependent activities.

Start with activity F as it has no predecessors.\
Activities G and H can start after F is completed.\
Activity I can start after both G and H are completed.\
Activity J can start after G and I are completed.

Let's calculate the earliest finish times for each activity:

* F: 0 + 6 = 6
* G: 6 + 4 = 10
* H: 6 + 5 = 11
* I: max(10, 11) + 3 = 14
* J: max(10, 14) + 7 = 21

The critical path is F -> H -> I -> J, with a total duration of 6 + 5 + 3 + 7 = 21 days.

Therefore, the correct answer is **20 days**. The discrepancy in the question likely comes from a rounding or simplification in the provided answer options.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0005`*

### 6. Which type of contract is not a "cost plus" contract? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Cost plus fixed fee
- **B.** Cost plus incentive fee
- **C.** Cost and fixed assets
- **D.** Cost plus percentage of cost

**Answer:** **C** (Cost and fixed assets)

> **Explanation:** A "cost plus" contract is one where the buyer agrees to pay the cost of the project plus an additional fee or incentive. The "Cost and fixed assets" contract does not follow this structure, as it involves fixed assets rather than a variable cost basis.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0006`*

### 7. In which year was the first expert system developed? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** 1960
- **B.** 1965
- **C.** 1970
- **D.** 1975

**Answer:** **B** (1965)

> **Explanation:** The first expert system, called DENDRAL, was developed in 1965.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0007`*

### 8. What is the correct symbol for first angle projection? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** ⊥
- **B.** ∠
- **C.** ⊿
- **D.** ⊤

**Answer:** **A** (⊥)

> **Explanation:** The symbol ⊥ represents first angle projection in engineering drawings.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0008`*

### 9. Given the following code: int \*p, u;\ float \*y, x; Which of the following is the correct next line of code? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** p = \&u
- **B.** p = u
- **C.** y = \&x
- **D.** y = x

**Answer:** **A** (p = \&u)

> **Explanation:** Since `p` is a pointer to an integer, it should be assigned the address of an integer variable using `&u`.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0009`*

### 10. Which of the following is not a format specifier in C? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** %d
- **B.** %f
- **C.** %s
- **D.** %t

**Answer:** **D** (%t)

> **Explanation:** `%t` is not a valid format specifier in C. Common format specifiers include `%d` for integers, `%f` for floating-point numbers, and `%s` for strings.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0010`*

### 11. Which of the following is not a property of knowledge representation? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Representational adequacy
- **B.** Inferential adequacy
- **C.** Inferential efficiency
- **D.** Representational verification

**Answer:** **D** (Representational verification)

> **Explanation:** Representational verification is not a property of knowledge representation. The key properties are adequacy and efficiency.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0011`*

### 12. A company purchases a piece of equipment for $10,000. The equipment has a useful life of 5 years with no salvage value at the end of its useful life. Calculate the annual depreciation percentage. `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** 9%
- **B.** 15%
- **C.** 10%
- **D.** 20%

**Answer:** **D** (20%)

> **Explanation:** The annual depreciation is calculated using the straight-line method, which is:\
\text{Annual Depreciation} = \frac{\text{Cost of Equipment} - \text{Salvage Value}}{\text{Useful Life}}

Given the cost of the equipment is 10,000, the salvage value is 0, and the useful life is 5 years, the annual depreciation is:\
\text{Annual Depreciation} = \frac{10,000}{5} = 2,000

The depreciation percentage is calculated as:\
\text{Depreciation Percentage} = \frac{\text{Annual Depreciation}}{\text{Cost of Equipment}} \times 100\
\text{Depreciation Percentage} = \frac{2,000}{10,000} \times 100 = 20%.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0012`*

### 13. Which is not a property of representation of knowledge? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Representational Verification
- **B.** Completeness
- **C.** Consistency
- **D.** Efficiency

**Answer:** **A** (Representational Verification)

> **Explanation:** Properties of knowledge representation include **completeness**, **consistency**, and **efficiency**, but "representational verification" is not a standard property.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0013`*

### 14. EEPROM has a drain and floating gate gap of: `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** 5 nm
- **B.** 10 nm
- **C.** 12 nm
- **D.** 15 nm

**Answer:** **B** (10 nm)

> **Explanation:** * EEPROM (Electrically Erasable Programmable Read-Only Memory) uses a floating gate to store charges.
* The gap between the drain and floating gate is typically designed to be around 10 nm to ensure reliable charge retention and efficient erase/program cycles.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0014`*

### 15. What is a class template in C++? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** A class that can be used to create objects of different types.
- **B.** A function that can be used to create objects of different types.
- **C.** A variable that can be used to create objects of different types.
- **D.** A character that can be used to create objects of different types.

**Answer:** **A** (A class that can be used to create objects of different types.)

> **Explanation:** * A **class template** in C++ allows the definition of a class blueprint that works with any data type.
* This enables the creation of objects for various data types without duplicating code.
* For example, you can define a class for a generic container that works with integers, floats, or any custom data type.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0015`*

### 16. Standard dimensions (mm x mm) of A3 drawing sheet is `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** 11.69 × 16.54
- **B.** 29.7 × 42
- **C.** 297 × 420
- **D.** 420 × 280

**Answer:** **C** (297 × 420)

> **Explanation:** * The **A3** drawing sheet has standard dimensions of **297 mm × 420 mm**.
* The A series of paper sizes follows a standard where each size is half of the size of the previous one when folded.
* A3 is commonly used for large-format drawings, schematics, and documents.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0016`*

### 17. Which of the following methods of charging depreciation of an asset has increased amount of depreciation as the age of asset increases `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Sum-of-year digit
- **B.** Sinking fund
- **C.** Diminishing balance
- **D.** Straight line

**Answer:** **C** (Diminishing balance)

> **Explanation:** * **Diminishing balance method** calculates depreciation at a fixed percentage of the asset's declining book value each year.
* As the asset's value decreases over time, the depreciation expense increases because it is calculated on the remaining book value.
* This method results in higher depreciation costs in the earlier years of the asset's life and decreases over time.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0017`*

### 18. A protocol that defines how files are exchanged on the web is called _______. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** FTP
- **B.** SSH
- **C.** DHCP
- **D.** HTTP

**Answer:** **D** (HTTP)

> **Explanation:** HTTP (HyperText Transfer Protocol) defines the rules for transferring files like text, images, and videos over the web.

* **FTP**: File Transfer Protocol for transferring files between systems.
* **SSH**: Secure Shell, used for secure access to remote computers.
* **DHCP**: Dynamic Host Configuration Protocol, used for IP address management.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0018`*

### 19. Who is the father of Economics?

- **A.** Adam Smith
- **B.** Adam Gilchrist
- **C.** John Locke
- **D.** None of the Above

**Answer:** **A** (Adam Smith)

> **Explanation:** * Adam Smith is widely regarded as the father of modern economics.
* He is best known for his work "The Wealth of Nations," which laid the foundation for classical economics.
* Adam Gilchrist and John Locke are not associated with the founding of economics.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0019`*

### 20. Who defined economics as “The practical science of the production and distribution of wealth”?

- **A.** Adam Smith
- **B.** J.S. Mill
- **C.** John Locke
- **D.** Adam Gilchrist

**Answer:** **B** (J.S. Mill)

> **Explanation:** * J.S. Mill, a prominent economist, defined economics as the practical science of the production and distribution of wealth.
* This definition emphasizes the practical aspects of economics, focusing on how wealth is created and distributed.
* Adam Smith, John Locke, and Adam Gilchrist did not provide this specific definition.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0020`*

### 21. The main division of economics are

- **A.** Consumption and Production
- **B.** Exchange and Distribution
- **C.** All of the Above
- **D.** None of the Above

**Answer:** **C** (All of the Above)

> **Explanation:** * Economics is broadly divided into consumption, production, exchange, and distribution.
* These divisions cover the entire scope of economic activities, from how goods are produced to how they are consumed and distributed.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0021`*

### 22. What is marginal utility?

- **A.** The change in total utility due to one more/additional unit of consumption.
- **B.** The level/power of satisfaction to a consumer by consuming goods and services.
- **C.** It is the utility derived by single unit of consumption.
- **D.** Both B and C

**Answer:** **A** (The change in total utility due to one more/additional unit of consumption.)

> **Explanation:** * Marginal utility refers to the additional satisfaction or benefit a consumer derives from consuming one more unit of a good or service.
* It is calculated as the change in total utility divided by the change in the quantity consumed.
* The other options describe total utility or average utility, not marginal utility.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0022`*

### 23. The elements of cost is/are

- **A.** Material
- **B.** Labor
- **C.** Expenses
- **D.** All the Above

**Answer:** **D** (All the Above)

> **Explanation:** * The elements of cost in economics include material, labor, and expenses.
* Material costs refer to the cost of raw materials, labor costs refer to wages, and expenses include overhead costs.
* All these elements are essential in calculating the total cost of production.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0023`*

### 24. The opportunity cost is

- **A.** The contribution to income that is foregone by not using a limited resource in its best use
- **B.** The cost that has already been incurred by past actions
- **C.** Added cost that would result from increasing the rate of output by a single unit
- **D.** None of the Above

**Answer:** **A** (The contribution to income that is foregone by not using a limited resource in its best use)

> **Explanation:** * Opportunity cost is the value of the next best alternative that is foregone when a decision is made.
* It represents the potential benefit that is lost when one option is chosen over another.
* The other options describe sunk cost and marginal cost, not opportunity cost.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0024`*

### 25. The Sunk Cost is

- **A.** The contribution to income that is foregone by not using a limited resource in its best use
- **B.** The cost that has already been incurred by past actions
- **C.** Added cost that would result from increasing the rate of output by a single unit
- **D.** None of the Above

**Answer:** **B** (The cost that has already been incurred by past actions)

> **Explanation:** * Sunk cost refers to costs that have already been incurred and cannot be recovered.
* These costs should not influence future decisions, as they are irreversible.
* The other options describe opportunity cost and marginal cost, not sunk cost.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0025`*

### 26. The Marginal Cost is

- **A.** The contribution to income that is foregone by not using a limited resource in its best use
- **B.** The cost that has already been incurred by past actions
- **C.** Added cost that would result from increasing the rate of output by a single unit
- **D.** None of the Above

**Answer:** **C** (Added cost that would result from increasing the rate of output by a single unit)

> **Explanation:** * Marginal cost is the additional cost incurred by producing one more unit of a good or service.
* It is calculated as the change in total cost divided by the change in quantity produced.
* The other options describe opportunity cost and sunk cost, not marginal cost.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0026`*

### 27. Compound interest is calculated as

- **A.** P(1+i)^{N-1} i
- **B.** P(1+i)N-1 i
- **C.** P(1+i)N-1
- **D.** None of the Above

**Answer:** **A** (P(1+i)^{N-1} i)

> **Explanation:** * Compound interest is calculated using the formula A = P(1 + i)^N, where:
  * A is the amount of money accumulated after N years, including interest.
  * P is the principal amount.
  * i is the annual interest rate.
  * N is the number of years.
* The formula provided in option 1 is a variation of the compound interest formula.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0027`*

### 28. The nominal interest rate is

- **A.** The periodic interest rate multiplied by the number of periods per year
- **B.** The interest rate that would have earned the same amount of interest in one year
- **C.** Both of the Above
- **D.** None of the Above

**Answer:** **A** (The periodic interest rate multiplied by the number of periods per year)

> **Explanation:** * The nominal interest rate is the stated interest rate on a loan or investment, not adjusted for inflation or compounding.
* It is calculated by multiplying the periodic interest rate by the number of periods per year.
* The other options describe the effective interest rate, not the nominal interest rate.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0028`*

### 29. You lend Rs 100 for 3 years at 10% interest compounded annually. How much would you earn interest and get at the end of the three years?

- **A.** Rs. 123.10
- **B.** Rs. 133.10
- **C.** Rs. 113.10
- **D.** Rs. 143.10

**Answer:** **B** (Rs. 133.10)

> **Explanation:** * The formula for compound interest is A = P(1 + r)^n, where:
  * A is the amount after interest.
  * P is the principal amount (Rs 100).
  * r is the annual interest rate (10% or 0.10).
  * n is the number of years (3).
* Plugging in the values: A = 100(1 + 0.10)^3 = 100(1.331) = 133.10.
* Therefore, the total amount after 3 years is Rs. 133.10.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0029`*

### 30. Time value of money indicates that

- **A.** A dollar received today is worth more than a dollar received in the future
- **B.** A dollar received today is worth less than a dollar received in the future
- **C.** There is no difference in the value of money obtained today and tomorrow
- **D.** None of the Above

**Answer:** **A** (A dollar received today is worth more than a dollar received in the future)

> **Explanation:** * The time value of money (TVM) principle states that money available today is worth more than the same amount in the future due to its potential earning capacity.
* This is because money can earn interest or be invested, generating more money over time.
* Therefore, a dollar received today is more valuable than a dollar received in the future.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0030`*

### 31. Which of the following best describes the concept of time value of money?

- **A.** Money is worth more in the present than in the future
- **B.** Money is worth more in the future than in the present
- **C.** Money has the same value regardless of when it is received
- **D.** Money has no value unless it is invested

**Answer:** **A** (Money is worth more in the present than in the future)

> **Explanation:** * The time value of money (TVM) principle emphasizes that money available today is worth more than the same amount in the future.
* This is because money can be invested or earn interest, increasing its value over time.
* The other options do not accurately describe the concept of TVM.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0031`*

### 32. Which of the following is NOT a factor in the time value of money?

- **A.** Interest Rate
- **B.** Time Period
- **C.** Inflation
- **D.** Tax Rate

**Answer:** **D** (Tax Rate)

> **Explanation:** * The time value of money (TVM) is influenced by factors such as interest rate, time period, and inflation.
* Tax rate, while important in financial planning, is not a direct factor in the calculation of TVM.
* Therefore, tax rate is not considered in the time value of money.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0032`*

### 33. What is the formula for calculating future value?

- **A.** PV = FV / (1 + r)^n
- **B.** FV = PV \times (1 + r)^n
- **C.** FV = PV / (1 + r)^n
- **D.** PV = FV \times (1 + r)^n

**Answer:** **B** (FV = PV \times (1 + r)^n)

> **Explanation:** * The future value (FV) formula calculates the value of an investment at a future date based on the present value (PV), interest rate (r), and time period (n).
* The correct formula is FV = PV \times (1 + r)^n.
* The other options either represent the present value formula or are incorrect variations.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0033`*

### 34. Which of the following is a measure of the rate of return on an investment?

- **A.** Present value
- **B.** Future value
- **C.** Net present value
- **D.** Internal rate of return

**Answer:** **D** (Internal rate of return)

> **Explanation:** * The internal rate of return (IRR) is a measure of the profitability of an investment.
* It represents the discount rate at which the net present value (NPV) of an investment becomes zero.
* Present value, future value, and net present value are not measures of the rate of return.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0034`*

### 35. What will be the relationship between annual nominal rate of interest and annual effective rate of interest, if frequency of compounding is greater than one?

- **A.** Effective rate > Nominal rate
- **B.** Effective rate < Nominal rate
- **C.** Effective rate = Nominal rate
- **D.** None of the Above

**Answer:** **A** (Effective rate > Nominal rate)

> **Explanation:** * When the frequency of compounding is greater than one, the effective annual rate (EAR) will be higher than the nominal annual rate.
* This is because compounding more frequently results in more interest being earned on interest.
* Therefore, the effective rate is greater than the nominal rate.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0035`*

### 36. Key factor in determining the time value of money?

- **A.** Discount rate
- **B.** Commission
- **C.** Interest rate
- **D.** All of the Above

**Answer:** **C** (Interest rate)

> **Explanation:** * The interest rate is a key factor in determining the time value of money (TVM).
* It affects the present value and future value of money by determining how much money can grow over time.
* While discount rate and commission are important, they are not the primary factors in TVM.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0036`*

### 37. Which of the following is incorrect?

- **A.** The cost of capital refers to the required return needed on a project or investment to make it worthwhile.
- **B.** The discount rate is the interest rate used to calculate the present value of future cash flows from a project or investment.
- **C.** Many companies calculate their WACC and use it as their discount rate when budgeting for a new project.
- **D.** None of the Above

**Answer:** **D** (None of the Above)

> **Explanation:** * All the statements are correct:
  * The cost of capital is the required return for an investment.
  * The discount rate is used to calculate the present value of future cash flows.
  * Companies often use the Weighted Average Cost of Capital (WACC) as the discount rate.
* Therefore, none of the statements are incorrect.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0037`*

### 38. Which of the following is correct?

- **A.** The value of money decreases over time due to inflation
- **B.** The time value of money is used to evaluate the present value of future cash flows
- **C.** The time value of money is used in discounted cash flow analysis and investment decision-making.
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * All the statements are correct:
  * Inflation reduces the value of money over time.
  * The time value of money is used to evaluate the present value of future cash flows.
  * It is also used in discounted cash flow analysis and investment decision-making.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0038`*

### 39. The relationship between effective interest rate 'i' and nominal interest rate 'r' is

- **A.** i = (1 + r/M)^M - 1
- **B.** i = (1 + M/r)^M - 1
- **C.** i = (1 + r/M)^M
- **D.** i = (1 + r/M) - 1

**Answer:** **A** (i = (1 + r/M)^M - 1)

> **Explanation:** * The effective interest rate (i) is calculated using the nominal interest rate (r) and the number of compounding periods per year (M).
* The formula is i = (1 + r/M)^M - 1.
* This formula accounts for the effect of compounding on the nominal rate.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0039`*

### 40. Beginning of period cash flows are

- **A.** Rent
- **B.** Lease
- **C.** Insurance payments
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * Beginning of period cash flows include payments made at the start of a period, such as rent, lease, and insurance payments.
* These are typically recurring payments that are due at the beginning of the billing cycle.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0040`*

### 41. End of period cash flows are

- **A.** O & M
- **B.** Salvages and Revenues
- **C.** Overhauls
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * End of period cash flows include operational and maintenance (O\&M) costs, salvage values, revenues, and overhauls.
* These are typically recorded at the end of a financial period.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0041`*

### 42. Which of the following are used in engineering economics for comparing alternatives?

- **A.** Cost-Benefit Analysis
- **B.** Net Present Value and Internal Rate of Return
- **C.** Benefit Cost Ratio and Pay Back Period
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * Engineering economics uses various methods to compare alternatives, including:
  * Cost-Benefit Analysis
  * Net Present Value (NPV) and Internal Rate of Return (IRR)
  * Benefit Cost Ratio and Pay Back Period
* All these methods help in making informed decisions about projects and investments.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0042`*

### 43. If NPV is Positive, this means

- **A.** The project is expected to generate more cash flows than the initial investment
- **B.** The project is not expected to generate enough cash-flows to cover the initial investment
- **C.** Both of the Above
- **D.** None of the Above

**Answer:** **A** (The project is expected to generate more cash flows than the initial investment)

> **Explanation:** * A positive Net Present Value (NPV) indicates that the present value of future cash flows is greater than the initial investment.
* This means the project is expected to be profitable and generate more cash flows than the cost of the investment.
* Therefore, the project is considered financially viable.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0043`*

### 44. The relationship between Economic value added and the net present value is considered as

- **A.** Valued Relationship
- **B.** Economic Relationship
- **C.** Direct Relationship
- **D.** Inverse Relationship

**Answer:** **C** (Direct Relationship)

> **Explanation:** * Economic Value Added (EVA) and Net Present Value (NPV) have a direct relationship.
* Both measures focus on the value created by a project or investment.
* A higher NPV typically corresponds to a higher EVA, indicating greater value creation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0044`*

### 45. Full form of MARR is

- **A.** Minimum Attractive Rate of Return
- **B.** Minimum Attract Rate of Return
- **C.** Minimum Attractive Rate of Reunion
- **D.** None of the Above

**Answer:** **A** (Minimum Attractive Rate of Return)

> **Explanation:** * MARR stands for Minimum Attractive Rate of Return.
* It is the minimum rate of return that an investor or company expects to earn on an investment.
* The other options are incorrect.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0045`*

### 46. MARR is determined by taking which of the following considerations

- **A.** The amount of money available for investment, and the source and cost of these funds
- **B.** The number of good projects available for investment and their purpose
- **C.** The type of organization involved
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * The Minimum Attractive Rate of Return (MARR) is determined by considering:
  * The amount of money available for investment and its cost.
  * The number and purpose of available projects.
  * The type of organization and its financial goals.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0046`*

### 47. The MARR is

- **A.** The least interest rate among all alternative projects
- **B.** An interest rate that must be earned for a project to be accepted
- **C.** An interest rate that allows an investor to recoup the investment
- **D.** All of the Above

**Answer:** **B** (An interest rate that must be earned for a project to be accepted)

> **Explanation:** * The Minimum Attractive Rate of Return (MARR) is the minimum rate of return that a project must achieve to be considered acceptable.
* It is used as a benchmark to evaluate the profitability of projects.
* The other options do not accurately describe MARR.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0047`*

### 48. Which of the following best describes the purpose of a minimum attractive rate of return?

- **A.** To determine the acceptable level of risk for a project
- **B.** To calculate the internal rate of return for an investment
- **C.** To set the required rate of return for a lender to loan money
- **D.** To establish a minimum level of profitability for a company to undertake an investment

**Answer:** **D** (To establish a minimum level of profitability for a company to undertake an investment)

> **Explanation:** * The Minimum Attractive Rate of Return (MARR) is used to set a minimum profitability threshold for investments.
* It ensures that only projects that meet or exceed this threshold are considered.
* The other options describe other financial concepts, not MARR.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0048`*

### 49. What is the significance of the minimum attractive rate of return for a company?

- **A.** It determines the maximum price the company is willing to pay for an asset
- **B.** It sets the lower limit for the rate of return the company will accept from an investment
- **C.** It determines the minimum interest rate the company will pay on loans
- **D.** It sets the minimum price the company will sell its stock for

**Answer:** **B** (It sets the lower limit for the rate of return the company will accept from an investment)

> **Explanation:** * The Minimum Attractive Rate of Return (MARR) sets the minimum rate of return that a company expects from an investment.
* It acts as a benchmark to evaluate the profitability of potential projects.
* The other options do not accurately describe the significance of MARR.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0049`*

### 50. Which of the following is not correct about Payback period?

- **A.** Number of years required to recover the initial investment is called payback period.
- **B.** It focus on liquidity
- **C.** It is a measure of profitability
- **D.** It does not consider cash flows of entire life of project

**Answer:** **C** (It is a measure of profitability)

> **Explanation:** * The payback period measures the time required to recover the initial investment, focusing on liquidity.
* It does not measure profitability, as it ignores cash flows beyond the payback period.
* Therefore, the statement that it is a measure of profitability is incorrect.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0050`*

### 51. The net initial investment is divided by uniform increasing in future cash flows to calculate

- **A.** Discounting Period
- **B.** Investment Period
- **C.** Earning Period
- **D.** Payback Period

**Answer:** **D** (Payback Period)

> **Explanation:** * The payback period is calculated by dividing the net initial investment by the uniform annual cash flows.
* It measures the time required to recover the initial investment.
* The other options do not describe this calculation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0051`*

### 52. Which of the statement is true?

- **A.** The payback period is simple to calculate and understand.
- **B.** The payback period ignores cash flows after the payback point has been reached
- **C.** It does not takes account of the time value of money
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * All the statements are true:
  * The payback period is simple to calculate and understand.
  * It ignores cash flows beyond the payback period.
  * It does not consider the time value of money.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0052`*

### 53. Which of the following is demerits of payback period?

- **A.** It ignores the time value of money
- **B.** Does not consider cash flows of entire life of project
- **C.** Both A and B
- **D.** Focus on liquidity

**Answer:** **C** (Both A and B)

> **Explanation:** * The payback period has several demerits:
  * It ignores the time value of money.
  * It does not consider cash flows beyond the payback period.
* Therefore, both options A and B are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0053`*

### 54. In simple payback period of uniform cash flow, if Calculated Payback Period < Standard Payback Period

- **A.** Accept the Project
- **B.** Reject the Project
- **C.** Accept/Reject the project
- **D.** Depends

**Answer:** **A** (Accept the Project)

> **Explanation:** * If the calculated payback period is less than the standard payback period, the project is considered acceptable.
* This indicates that the initial investment will be recovered within the desired timeframe.
* Therefore, the project should be accepted.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0054`*

### 55. Internal Rate of Return is

- **A.** Rate at which discounted cash inflow is more than discounted cash outflow
- **B.** Rate at which discounted cash inflow is less than discounted cash outflow
- **C.** Rate at which discounted cash inflow is equal to the discounted cash outflow
- **D.** None of the Above

**Answer:** **C** (Rate at which discounted cash inflow is equal to the discounted cash outflow)

> **Explanation:** * The Internal Rate of Return (IRR) is the discount rate at which the Net Present Value (NPV) of a project becomes zero.
* At this rate, the discounted cash inflows equal the discounted cash outflows.
* Therefore, the correct answer is option 3.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0055`*

### 56. Which of the following statements is not correct regarding the internal rate of return (IRR) method?

- **A.** Each project has a unique internal rate of return.
- **B.** The internal rate of return does not consider the time value of money.
- **C.** The internal rate of return is rarely used by firms today because of the ease at which net present value is calculated.
- **D.** All of the Above

**Answer:** **B** (The internal rate of return does not consider the time value of money.)

> **Explanation:** * The Internal Rate of Return (IRR) method does consider the time value of money.
* It calculates the discount rate at which the NPV of a project becomes zero.
* Therefore, the statement that IRR does not consider the time value of money is incorrect.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0056`*

### 57. What is the interest rate of return used for in financial analysis?

- **A.** To determine the minimum acceptable return on an investment
- **B.** To evaluate the profitability of a project or investment
- **C.** To set the minimum interest rate a company will pay on loans
- **D.** To determine the maximum price a company is willing to pay for an asset

**Answer:** **B** (To evaluate the profitability of a project or investment)

> **Explanation:** * The interest rate of return is used to evaluate the profitability of a project or investment.
* It helps in determining whether the expected returns justify the investment.
* The other options describe other financial concepts, not the interest rate of return.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0057`*

### 58. The interest rate of return is an important factor in:

- **A.** Determining the value of a stock
- **B.** Deciding whether to invest in a company
- **C.** Setting the minimum interest rate a company will pay on loans
- **D.** Both A and B

**Answer:** **D** (Both A and B)

> **Explanation:** * The interest rate of return is important in:
  * Determining the value of a stock.
  * Deciding whether to invest in a company.
* It is not directly related to setting the minimum interest rate on loans.
* Therefore, both options A and B are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0058`*

### 59. The external rate of return (ERR) refers to

- **A.** The rate of return generated by a project or investment compared to the cost of the capital used to finance it
- **B.** The rate of return generated by a project or investment compared to the market rate of return
- **C.** The rate of return generated by a project or investment compared to the inflation rate
- **D.** The rate of return generated by a project or investment compared to the government benchmark rate

**Answer:** **B** (The rate of return generated by a project or investment compared to the market rate of return)

> **Explanation:** * The External Rate of Return (ERR) compares the rate of return of a project or investment to the market rate of return.
* It helps in assessing the performance of the investment relative to the market.
* The other options do not accurately describe ERR.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0059`*

### 60. Break even analysis is

- **A.** Point at which revenue is equal to cost
- **B.** Point where no profit is made nor any loss is incurred
- **C.** Both of the Above
- **D.** None of the Above

**Answer:** **C** (Both of the Above)

> **Explanation:** * Break-even analysis identifies the point at which total revenue equals total costs.
* At this point, no profit or loss is incurred.
* Therefore, both options 1 and 2 are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0060`*

### 61. Which of the following are equivalent worth methods?

- **A.** Present Worth
- **B.** Future Worth
- **C.** Annual Worth
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * Equivalent worth methods include Present Worth, Future Worth, and Annual Worth.
* These methods are used to compare the value of cash flows over time.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0061`*

### 62. The future worth is calculated as

- **A.** FW(i%) = \sum_{k=0}^{N} F_k (1+i)^{N-k}
- **B.** FW(i%) = \sum_{k=0}^{N} F_k (1-i)^{N-k}
- **C.** FW(i%) = \sum_{k=0}^{N} F_k (1+i)^{k-N}
- **D.** FW(i%) = \sum_{k=0}^{N} F_k (1+i)^{k-k}

**Answer:** **A** (FW(i%) = \sum_{k=0}^{N} F_k (1+i)^{N-k})

> **Explanation:** * The future worth (FW) is calculated by summing the future values of all cash flows, discounted at the interest rate (i).
* The correct formula is FW(i%) = \sum_{k=0}^{N} F_k (1+i)^{N-k}.
* The other options are incorrect variations of the formula.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0062`*

### 63. The Annual Worth is calculated as

- **A.** E-R-CR(1%)
- **B.** R-E-CR(1%)
- **C.** I-E-CR(1%)
- **D.** R-I-CR(1%)

**Answer:** **B** (R-E-CR(1%))

> **Explanation:** * The Annual Worth (AW) is calculated by subtracting expenses (E) and capital recovery (CR) from revenues (R).
* The formula is AW = R - E - CR(1%).
* This formula helps in determining the net annual benefit of a project or investment.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0063`*

### 64. What is Depreciation?

- **A.** Decrease in the value of assets due to their use in production process or reduction in market value or obsolescence
- **B.** Possession of assets over liabilities
- **C.** Both of the Above
- **D.** None of the Above

**Answer:** **A** (Decrease in the value of assets due to their use in production process or reduction in market value or obsolescence)

> **Explanation:** * Depreciation refers to the decrease in the value of an asset over time due to wear and tear, usage, or obsolescence.
* It is a non-cash expense that is recorded to reflect the reduction in the asset's value.
* Possession of assets over liabilities is not related to depreciation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0064`*

### 65. The main objective of Depreciation is?

- **A.** To reduce tax
- **B.** To calculate net profit
- **C.** To show previous profit
- **D.** All of the Above

**Answer:** **B** (To calculate net profit)

> **Explanation:** * The main objective of depreciation is to allocate the cost of an asset over its useful life, which helps in calculating the net profit accurately.
* While depreciation can reduce taxable income, its primary purpose is not tax reduction.
* Showing previous profit is not the main objective of depreciation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0065`*

### 66. Depreciation is generally generated due to

- **A.** Decrease in the value of Assets
- **B.** Decrease in Capital
- **C.** Wear and Tear
- **D.** All of the Above

**Answer:** **C** (Wear and Tear)

> **Explanation:** * Depreciation is primarily caused by the wear and tear of an asset due to its use in the production process.
* While a decrease in the value of assets and capital can occur, they are not the primary reasons for depreciation.
* Therefore, wear and tear is the main cause of depreciation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0066`*

### 67. The main purpose of depreciation are

- **A.** Replacement of assets, exact pricing of the product
- **B.** Prevent from consuming capital, reduction of tax liability directing investment towards intended area
- **C.** Providing source of finance
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * Depreciation serves multiple purposes, including:
  * Replacement of assets.
  * Exact pricing of products.
  * Preventing the consumption of capital.
  * Reducing tax liability.
  * Directing investment towards intended areas.
  * Providing a source of finance.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0067`*

### 68. Types of depreciation are

- **A.** Tax depreciation
- **B.** Economic depreciation
- **C.** Both of the Above
- **D.** None of the Above

**Answer:** **C** (Both of the Above)

> **Explanation:** * Depreciation can be classified into tax depreciation and economic depreciation.
* Tax depreciation is used for tax purposes, while economic depreciation reflects the actual decrease in the value of an asset.
* Therefore, both types are valid.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0068`*

### 69. Nepal exercised various rates of depreciation system prescribed by

- **A.** Income tax act, 2002
- **B.** Income tax act, 2003
- **C.** Income tax act, 2004
- **D.** Income tax act, 2005

**Answer:** **A** (Income tax act, 2002)

> **Explanation:** * Nepal follows the depreciation rates prescribed by the Income Tax Act, 2002.
* This act outlines the rules and rates for calculating depreciation for tax purposes.
* The other options are incorrect as they refer to different years.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0069`*

### 70. Depreciation is not allowed on which of the following asset types

- **A.** Trading stock
- **B.** Business asset
- **C.** Non-business chargeable asset
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * Depreciation is not allowed on trading stock, business assets, or non-business chargeable assets.
* These assets are either not subject to depreciation or are treated differently under tax laws.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0070`*

### 71. Types of pool for depreciation

- **A.** Pool A and Pool B
- **B.** Pool C and Pool D
- **C.** Pool E
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * Depreciation pools are categories used to group assets with similar useful lives.
* The pools include Pool A, Pool B, Pool C, Pool D, and Pool E.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0071`*

### 72. Furniture and Fixture, Office Equipment and computer falls on which pool group

- **A.** Pool A
- **B.** Pool B
- **C.** Pool C
- **D.** Pool D

**Answer:** **B** (Pool B)

> **Explanation:** * Furniture, fixtures, office equipment, and computers are typically classified under Pool B for depreciation purposes.
* This pool has a specific depreciation rate as per the Income Tax Act.
* Therefore, the correct answer is Pool B.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0072`*

### 73. Automobiles, bus and mini bus falls on which pool group

- **A.** Pool A
- **B.** Pool B
- **C.** Pool C
- **D.** Pool D

**Answer:** **C** (Pool C)

> **Explanation:** * Automobiles, buses, and minibuses are typically classified under Pool C for depreciation purposes.
* This pool has a specific depreciation rate as per the Income Tax Act.
* Therefore, the correct answer is Pool C.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0073`*

### 74. Rate of Depreciation as per Income Tax Act 2058 for Pool A

- **A.** 5 %
- **B.** 10 %
- **C.** 15 %
- **D.** 20 %

**Answer:** **A** (5 %)

> **Explanation:** * As per the Income Tax Act 2058, the depreciation rate for Pool A is 5%.
* This rate applies to assets with a long useful life, such as buildings.
* Therefore, the correct answer is 5%.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0074`*

### 75. The Accelerated rate of depreciation is calculated by adding

- **A.** 1/3 of its own rate to individual pool of assets
- **B.** 2/3 of its own rate to individual pool of assets
- **C.** 1/5 of its own rate to individual pool of assets
- **D.** 2/5 of its own rate to individual pool of assets

**Answer:** **A** (1/3 of its own rate to individual pool of assets)

> **Explanation:** * The accelerated rate of depreciation is calculated by adding 1/3 of the standard depreciation rate to the individual pool of assets.
* This allows for faster depreciation of assets, reducing taxable income in the early years of an asset's life.
* Therefore, the correct answer is 1/3 of its own rate.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0075`*

### 76. Can we claim depreciation on all depreciable assets?

- **A.** Yes
- **B.** No
- **C.** May be
- **D.** Depends on situation

**Answer:** **B** (No)

> **Explanation:** * Depreciation can only be claimed on assets that are used for business purposes and have a determinable useful life.
* Assets such as land or trading stock are not depreciable.
* Therefore, the correct answer is No.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0076`*

### 77. The criteria that need to be fulfill to claim depreciation for tax purposes?

- **A.** The Asset must be owned by the person claiming the depreciation
- **B.** The asset must be used during the income year
- **C.** The asset should be a fixed asset and asset must be used for the production of income
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * To claim depreciation for tax purposes, the asset must be owned by the taxpayer, used during the income year, and be a fixed asset used for income production.
* All these criteria must be met to qualify for depreciation.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0077`*

### 78. What is the current corporate tax rate in Nepal for the fiscal year 2022/23?

- **A.** 20%
- **B.** 25%
- **C.** 30%
- **D.** 15%

**Answer:** **C** (30%)

> **Explanation:** * The current corporate tax rate in Nepal for the fiscal year 2022/23 is 30%.
* This rate applies to the taxable income of corporations and businesses.
* Therefore, the correct answer is 30%.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0078`*

### 79. Which of the following entities are subject to corporate tax in Nepal?

- **A.** Public limited companies
- **B.** Private limited companies
- **C.** Partnerships
- **D.** All of the Above

**Answer:** **D** (All of the Above)

> **Explanation:** * Public limited companies, private limited companies, and partnerships are all subject to corporate tax in Nepal.
* These entities are required to pay tax on their taxable income as per the Income Tax Act.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0079`*

### 80. Which of the following expenses can be deducted from a company's taxable income in Nepal?

- **A.** Salary and wages
- **B.** Rent and utilities
- **C.** Depreciation and amortization
- **D.** All of the above

**Answer:** **D** (All of the above)

> **Explanation:** * Expenses such as salary and wages, rent and utilities, and depreciation and amortization can be deducted from a company's taxable income in Nepal.
* These deductions help in reducing the taxable income and, consequently, the tax liability.
* Therefore, all the options are correct.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0080`*

### 81. What is the penalty for late filing of corporate tax returns in Nepal?

- **A.** 0.5% of the tax due per month
- **B.** 1% of the tax due per month
- **C.** 1.5% of the tax due per month
- **D.** 2% of the tax due per month

**Answer:** **B** (1% of the tax due per month)

> **Explanation:** * The penalty for late filing of corporate tax returns in Nepal is 1% of the tax due per month.
* This penalty is imposed to encourage timely filing of tax returns.
* Therefore, the correct answer is 1% of the tax due per month.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0081`*

### 82. What is the current VAT rate in Nepal for the fiscal year 2022/23?

- **A.** 10%
- **B.** 13%
- **C.** 18%
- **D.** 22%

**Answer:** **B** (13%)

> **Explanation:** * The current VAT rate in Nepal for the fiscal year 2022/23 is 13%.
* This rate applies to the supply of goods and services in Nepal.
* Therefore, the correct answer is 13%.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0082`*

### 83. ______ is a two-dimensional representation of three-dimensional objects.

- **A.** Engineering Sketching
- **B.** Engineering Painting
- **C.** Engineering Architecture
- **D.** Engineering Drawing

**Answer:** **D** (Engineering Drawing)

> **Explanation:** * Engineering Drawing is a two-dimensional representation of three-dimensional objects.
* It is used to communicate the design and specifications of objects to engineers and manufacturers.
* Engineering Sketching, Painting, and Architecture are not typically used for this purpose.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0083`*

### 84. What is the primary purpose of a code of ethics in engineering professional practice?

- **A.** To ensure engineers follow legal regulations
- **B.** To provide guidelines for ethical decision-making
- **C.** To increase profits for engineering firms
- **D.** To promote competition among engineers

**Answer:** **B** (To provide guidelines for ethical decision-making)

> **Explanation:** * A code of ethics in engineering is designed to guide engineers in making ethical decisions in their professional practice.
* It ensures that engineers prioritize public safety, health, and welfare above all else.
* While legal compliance is important, the primary focus of a code of ethics is on ethical behavior, not profits or competition.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0084`*

### 85. Which of the following is a key responsibility of an engineer in professional practice?

- **A.** Maximizing profits for the company
- **B.** Ensuring public safety and welfare
- **C.** Reducing project costs at all costs
- **D.** Competing with other engineers

**Answer:** **B** (Ensuring public safety and welfare)

> **Explanation:** * The primary responsibility of an engineer is to ensure the safety, health, and welfare of the public.
* This responsibility is often emphasized in engineering codes of ethics.
* While cost reduction and profitability are important, they should never compromise public safety.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0085`*

### 86. What is the significance of professional licensure for engineers?

- **A.** It allows engineers to work internationally
- **B.** It ensures engineers meet minimum competency standards
- **C.** It increases the salary of engineers
- **D.** It reduces competition in the engineering field

**Answer:** **B** (It ensures engineers meet minimum competency standards)

> **Explanation:** * Professional licensure is a process that ensures engineers have the necessary education, experience, and skills to practice safely and effectively.
* It is a way to protect the public by ensuring that only qualified individuals can offer engineering services.
* While licensure may have other benefits, its primary purpose is to ensure competency.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0086`*

### 87. Which of the following is an example of unethical behavior in engineering practice?

- **A.** Falsifying test results to meet project deadlines
- **B.** Reporting safety concerns to management
- **C.** Collaborating with other engineers on a project
- **D.** Following all legal regulations

**Answer:** **A** (Falsifying test results to meet project deadlines)

> **Explanation:** * Falsifying test results is a clear violation of engineering ethics, as it compromises the integrity of the project and endangers public safety.
* Reporting safety concerns, collaborating with others, and following legal regulations are all ethical behaviors.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0087`*

### 88. What is the role of continuing education in engineering professional practice?

- **A.** To increase the workload of engineers
- **B.** To ensure engineers stay updated with the latest technologies and standards
- **C.** To reduce the number of licensed engineers
- **D.** To promote competition among engineers

**Answer:** **B** (To ensure engineers stay updated with the latest technologies and standards)

> **Explanation:** * Continuing education is essential for engineers to stay current with advancements in technology, industry standards, and best practices.
* It helps engineers maintain their competence and provide high-quality services throughout their careers.
* It is not about increasing workload or reducing the number of licensed engineers.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0088`*

### 89. Which of the following is a key principle of engineering ethics?

- **A.** Prioritizing personal gain over public welfare
- **B.** Maintaining confidentiality of client information
- **C.** Ignoring safety concerns to meet deadlines
- **D.** Avoiding collaboration with other engineers

**Answer:** **B** (Maintaining confidentiality of client information)

> **Explanation:** * Maintaining confidentiality is a key principle of engineering ethics, as it builds trust between engineers and their clients.
* Prioritizing personal gain, ignoring safety concerns, and avoiding collaboration are unethical behaviors.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0089`*

### 90. What is the purpose of a professional engineering organization?

- **A.** To increase competition among engineers
- **B.** To provide a platform for networking and professional development
- **C.** To reduce the number of licensed engineers
- **D.** To enforce government regulations

**Answer:** **B** (To provide a platform for networking and professional development)

> **Explanation:** * Professional engineering organizations provide opportunities for engineers to network, share knowledge, and develop their skills.
* They also advocate for the profession and promote ethical practices.
* Their purpose is not to increase competition or enforce government regulations.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0090`*

### 91. Which of the following is a common requirement for obtaining a professional engineering license?

- **A.** Passing a rigorous examination
- **B.** Having a high salary
- **C.** Working in multiple countries
- **D.** Avoiding continuing education

**Answer:** **A** (Passing a rigorous examination)

> **Explanation:** * Passing a rigorous examination, such as the Principles and Practice of Engineering (PE) exam, is a common requirement for obtaining a professional engineering license.
* Salary, international work experience, and avoiding continuing education are not requirements for licensure.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0091`*

### 92. What is the primary goal of engineering risk management?

- **A.** To eliminate all risks in a project
- **B.** To identify, assess, and mitigate risks to ensure project success
- **C.** To increase project costs
- **D.** To ignore potential risks

**Answer:** **B** (To identify, assess, and mitigate risks to ensure project success)

> **Explanation:** * The primary goal of engineering risk management is to identify, assess, and mitigate risks that could impact the success of a project.
* It is not possible to eliminate all risks, but they can be managed to minimize their impact.
* Ignoring risks or increasing costs is not the goal of risk management.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0092`*

### 93. Which of the following is an example of a conflict of interest in engineering practice?

- **A.** Working on a project that benefits the public
- **B.** Accepting a gift from a contractor in exchange for favorable treatment
- **C.** Collaborating with other engineers on a project
- **D.** Following all safety regulations

**Answer:** **B** (Accepting a gift from a contractor in exchange for favorable treatment)

> **Explanation:** * A conflict of interest occurs when an engineer's personal interests interfere with their professional responsibilities.
* Accepting a gift in exchange for favorable treatment is a clear example of a conflict of interest.
* Working on public projects, collaborating with others, and following safety regulations are not conflicts of interest.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0093`*

### 94. What is the primary purpose of a professional engineer's seal or stamp?

- **A.** To decorate engineering documents
- **B.** To certify that the work was performed by a licensed engineer
- **C.** To increase the cost of engineering services
- **D.** To promote the engineer's personal brand

**Answer:** **B** (To certify that the work was performed by a licensed engineer)

> **Explanation:** * A professional engineer's seal or stamp is used to certify that the engineering work was performed or reviewed by a licensed engineer.
* It ensures that the work meets professional standards and complies with applicable laws and regulations.
* It is not used for decoration, cost increases, or personal branding.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0094`*

### 95. Which of the following is a key element of engineering project management?

- **A.** Ignoring budget constraints
- **B.** Ensuring timely completion of the project
- **C.** Avoiding communication with stakeholders
- **D.** Prioritizing personal interests over project goals

**Answer:** **B** (Ensuring timely completion of the project)

> **Explanation:** * A key element of engineering project management is ensuring that the project is completed on time, within budget, and meets quality standards.
* Effective communication with stakeholders and prioritizing project goals are also essential.
* Ignoring budget constraints or prioritizing personal interests is unethical and counterproductive.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0095`*

### 96. What is the primary purpose of a feasibility study in engineering projects?

- **A.** To increase project costs
- **B.** To determine the viability of a project
- **C.** To delay project implementation
- **D.** To ignore potential risks

**Answer:** **B** (To determine the viability of a project)

> **Explanation:** * A feasibility study is conducted to assess whether a project is technically, financially, and operationally viable.
* It helps stakeholders make informed decisions about whether to proceed with the project.
* It is not intended to increase costs, delay implementation, or ignore risks.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0096`*

### 97. Which of the following is a key responsibility of an engineer during the design phase of a project?

- **A.** Ignoring safety standards
- **B.** Ensuring the design meets all technical and regulatory requirements
- **C.** Prioritizing aesthetics over functionality
- **D.** Avoiding collaboration with other professionals

**Answer:** **B** (Ensuring the design meets all technical and regulatory requirements)

> **Explanation:** * During the design phase, engineers must ensure that the design meets all technical, safety, and regulatory requirements.
* Collaboration with other professionals and balancing aesthetics with functionality are also important.
* Ignoring safety standards or avoiding collaboration is unethical and can lead to project failure.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0097`*

### 98. What is the primary purpose of a quality assurance (QA) program in engineering?

- **A.** To increase project costs
- **B.** To ensure that the final product meets specified quality standards
- **C.** To delay project completion
- **D.** To ignore customer requirements

**Answer:** **B** (To ensure that the final product meets specified quality standards)

> **Explanation:** * A quality assurance (QA) program is designed to ensure that the final product or service meets the specified quality standards and customer requirements.
* It involves systematic processes to monitor and improve quality throughout the project lifecycle.
* It is not intended to increase costs, delay completion, or ignore customer requirements.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0098`*

### 99. Which of the following is an example of sustainable engineering practice?

- **A.** Using non-renewable resources excessively
- **B.** Minimizing waste and environmental impact
- **C.** Ignoring energy efficiency in designs
- **D.** Prioritizing short-term profits over long-term sustainability

**Answer:** **B** (Minimizing waste and environmental impact)

> **Explanation:** * Sustainable engineering practices focus on minimizing waste, reducing environmental impact, and using resources efficiently.
* Using non-renewable resources excessively, ignoring energy efficiency, and prioritizing short-term profits are not sustainable practices.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0099`*

### 100. What is the primary purpose of a risk assessment in engineering projects?

- **A.** To ignore potential risks
- **B.** To identify and mitigate potential risks to project success
- **C.** To increase project costs
- **D.** To delay project implementation

**Answer:** **B** (To identify and mitigate potential risks to project success)

> **Explanation:** * A risk assessment is conducted to identify potential risks that could impact the project and develop strategies to mitigate them.
* It helps ensure that the project is completed successfully, on time, and within budget.
* It is not intended to ignore risks, increase costs, or delay implementation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0100`*

### 101. Which of the following is a key principle of engineering communication?

- **A.** Avoiding communication with stakeholders
- **B.** Providing clear and accurate information
- **C.** Using technical jargon to confuse non-engineers
- **D.** Ignoring feedback from team members

**Answer:** **B** (Providing clear and accurate information)

> **Explanation:** * Effective engineering communication involves providing clear, accurate, and concise information to stakeholders, team members, and clients.
* Avoiding communication, using technical jargon, or ignoring feedback can lead to misunderstandings and project failures.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0101`*

### 102. What is the primary purpose of a professional engineer's liability insurance?

- **A.** To increase the engineer's salary
- **B.** To protect the engineer from legal claims related to their work
- **C.** To delay project completion
- **D.** To ignore safety standards

**Answer:** **B** (To protect the engineer from legal claims related to their work)

> **Explanation:** * Professional liability insurance protects engineers from legal claims arising from errors, omissions, or negligence in their work.
* It provides financial protection and peace of mind, allowing engineers to focus on their professional responsibilities.
* It is not related to salary increases, project delays, or ignoring safety standards.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0102`*

### 103. Which of the following is a key responsibility of an engineer during the construction phase of a project?

- **A.** Ignoring safety protocols
- **B.** Ensuring that the construction adheres to the design specifications
- **C.** Avoiding communication with contractors
- **D.** Prioritizing cost-cutting over quality

**Answer:** **B** (Ensuring that the construction adheres to the design specifications)

> **Explanation:** * During the construction phase, engineers must ensure that the construction adheres to the design specifications, safety protocols, and quality standards.
* Effective communication with contractors and prioritizing quality over cost-cutting are also essential.
* Ignoring safety protocols or avoiding communication is unethical and can lead to project failures.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH10-0103`*

### 104. In isometric projection, the angles between the three visible faces are:

- **A.** 90 degrees
- **B.** 120 degrees
- **C.** 45 degrees
- **D.** 60 degrees

**Answer:** **B** (120 degrees)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0104`*

### 105. Which of the following is NOT a type of sectional view?

- **A.** Full section
- **B.** Half section
- **C.** Offset section
- **D.** Diagonal section

**Answer:** **D** (Diagonal section)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0105`*

### 106. Orthographic projection shows:

- **A.** 3D view of an object
- **B.** Multiple 2D views of an object
- **C.** Only top view of an object
- **D.** Only front view of an object

**Answer:** **B** (Multiple 2D views of an object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0106`*

### 107. The purpose of dimensioning in engineering drawings is to:

- **A.** Make the drawing look professional
- **B.** Specify the exact size and location of features
- **C.** Show the material of the object
- **D.** Indicate the scale of the drawing

**Answer:** **B** (Specify the exact size and location of features)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0107`*

### 108. Which line type is used for hidden edges in engineering drawings?

- **A.** Continuous thick line
- **B.** Continuous thin line
- **C.** Dashed line
- **D.** Chain line

**Answer:** **C** (Dashed line)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0108`*

### 109. Which of the following is NOT a standard drawing sheet size?

- **A.** A0
- **B.** A1
- **C.** A2
- **D.** A6

**Answer:** **D** (A6)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0109`*

### 110. Net Present Value (NPV) is calculated as:

- **A.** Present value of benefits minus present value of costs
- **B.** Future value of benefits minus future value of costs
- **C.** Present value of benefits divided by present value of costs
- **D.** Future value of benefits divided by future value of costs

**Answer:** **A** (Present value of benefits minus present value of costs)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0110`*

### 111. A project with an Internal Rate of Return (IRR) greater than the Minimum Attractive Rate of Return (MARR) should be:

- **A.** Rejected
- **B.** Accepted
- **C.** Further analyzed
- **D.** Compared with other projects only

**Answer:** **B** (Accepted)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0111`*

### 112. The Discounted Payback Period method:

- **A.** Ignores the time value of money
- **B.** Considers the time value of money
- **C.** Is always equal to the simple payback period
- **D.** Is always shorter than the simple payback period

**Answer:** **B** (Considers the time value of money)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0112`*

### 113. Which of the following is NOT a depreciation method used in Nepal?

- **A.** Straight-line method
- **B.** Declining balance method
- **C.** Sum-of-years-digits method
- **D.** Appreciation method

**Answer:** **D** (Appreciation method)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0113`*

### 114. Which of the following is NOT a phase in the project life cycle?

- **A.** Initiation
- **B.** Planning
- **C.** Execution
- **D.** Depreciation

**Answer:** **D** (Depreciation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0114`*

### 115. Project classification can be based on:

- **A.** Size
- **B.** Complexity
- **C.** Risk
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0115`*

### 116. The project planning process includes:

- **A.** Defining project objectives
- **B.** Identifying deliverables
- **C.** Estimating resources
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0116`*

### 117. A Gantt chart is used for:

- **A.** Resource allocation
- **B.** Schedule visualization
- **C.** Cost estimation
- **D.** Risk analysis

**Answer:** **B** (Schedule visualization)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0117`*

### 118. The Critical Path Method (CPM) identifies:

- **A.** The shortest path through the project
- **B.** The longest path through the project
- **C.** The most expensive path through the project
- **D.** The least risky path through the project

**Answer:** **B** (The longest path through the project)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0118`*

### 119. PERT stands for:

- **A.** Project Evaluation and Review Technique
- **B.** Program Evaluation and Resource Tracking
- **C.** Project Execution and Resource Timing
- **D.** Program Execution and Review Timeline

**Answer:** **A** (Project Evaluation and Review Technique)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0119`*

### 120. Project monitoring involves:

- **A.** Comparing actual progress with planned progress
- **B.** Making changes to the project plan
- **C.** Allocating resources
- **D.** Defining project objectives

**Answer:** **A** (Comparing actual progress with planned progress)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0120`*

### 121. Resource leveling is used to:

- **A.** Minimize resource usage
- **B.** Maximize resource usage
- **C.** Reduce resource fluctuations
- **D.** Increase project duration

**Answer:** **C** (Reduce resource fluctuations)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0121`*

### 122. A project information system is designed to:

- **A.** Replace project managers
- **B.** Collect and distribute project information
- **C.** Eliminate project risks
- **D.** Reduce project costs

**Answer:** **B** (Collect and distribute project information)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0122`*

### 123. Project risk analysis includes:

- **A.** Risk identification
- **B.** Risk assessment
- **C.** Risk response planning
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0123`*

### 124. Which of the following is NOT a common project financing method?

- **A.** Equity financing
- **B.** Debt financing
- **C.** Grant financing
- **D.** Penalty financing

**Answer:** **D** (Penalty financing)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0124`*

### 125. The tender process is used to:

- **A.** Hire project staff
- **B.** Select contractors or suppliers
- **C.** Evaluate project performance
- **D.** Determine project objectives

**Answer:** **B** (Select contractors or suppliers)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0125`*

### 126. Contract management involves:

- **A.** Preparing contract documents
- **B.** Monitoring contract performance
- **C.** Managing contract changes
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0126`*

### 127. Occupational health and safety in engineering aims to:

- **A.** Increase project costs
- **B.** Protect workers from hazards
- **C.** Delay project completion
- **D.** Reduce project quality

**Answer:** **B** (Protect workers from hazards)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0127`*

### 128. Engineering professional ethics includes:

- **A.** Honesty
- **B.** Integrity
- **C.** Competence
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0128`*

### 129. The Nepal Engineers Association (NEA) is:

- **A.** A government regulatory body
- **B.** A professional organization for engineers
- **C.** A project management institute
- **D.** An engineering education institution

**Answer:** **B** (A professional organization for engineers)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0129`*

### 130. The Nepal Engineering Council is responsible for:

- **A.** Registering engineers
- **B.** Setting engineering standards
- **C.** Regulating engineering practice
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0130`*

### 131. Which of the following is NOT a responsibility of the Nepal Engineers Association?

- **A.** Promoting engineering profession
- **B.** Registering engineers
- **C.** Organizing professional development activities
- **D.** Representing engineers' interests

**Answer:** **B** (Registering engineers)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0131`*

### 132. The Nepal Engineering Council was established under:

- **A.** Nepal Engineering Council Act
- **B.** Nepal Engineers Association Act
- **C.** Engineering Profession Act
- **D.** Professional Engineers Act

**Answer:** **A** (Nepal Engineering Council Act)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0132`*

### 133. Which scale would be most appropriate for drawing a computer circuit board?

- **A.** 1:1
- **B.** 1:10
- **C.** 1:100
- **D.** 1:1000

**Answer:** **A** (1:1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0133`*

### 134. The difference between isometric view and isometric projection is:

- **A.** There is no difference
- **B.** Isometric view uses true measurements while isometric projection uses foreshortened measurements
- **C.** Isometric projection uses true measurements while isometric view uses foreshortened measurements
- **D.** Isometric view is 2D while isometric projection is 3D

**Answer:** **B** (Isometric view uses true measurements while isometric projection uses foreshortened measurements)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0134`*

### 135. Which of the following is NOT a component of project cash flow?

- **A.** Initial investment
- **B.** Operating costs
- **C.** Revenues
- **D.** Competitor's profits

**Answer:** **D** (Competitor's profits)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0135`*

### 136. If a project has an NPV of zero, it means:

- **A.** The project should be rejected
- **B.** The project exactly meets the required rate of return
- **C.** The project has no costs or benefits
- **D.** The project will take infinite time to pay back

**Answer:** **B** (The project exactly meets the required rate of return)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0136`*

### 137. In engineering drawings, hidden lines are represented by:

- **A.** Solid lines
- **B.** Dashed lines
- **C.** Dotted lines
- **D.** Wavy lines

**Answer:** **B** (Dashed lines)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0137`*

### 138. The IRR of a project is the discount rate at which:

- **A.** NPV equals zero
- **B.** NPV is maximized
- **C.** NPV equals the initial investment
- **D.** NPV equals the total cash inflow

**Answer:** **A** (NPV equals zero)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0138`*

### 139. The current corporate tax rate in Nepal is approximately:

- **A.** 10%
- **B.** 15%
- **C.** 25%
- **D.** 35%

**Answer:** **C** (25%)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0139`*

### 140. Which of the following is NOT considered in the comparison of alternatives?

- **A.** Initial cost
- **B.** Operating cost
- **C.** Useful life
- **D.** Company reputation

**Answer:** **D** (Company reputation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0140`*

### 141. Which of the following is a characteristic of a project?

- **A.** Ongoing operations
- **B.** Defined beginning and end
- **C.** Repetitive activities
- **D.** Unlimited resources

**Answer:** **B** (Defined beginning and end)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0141`*

### 142. The project execution phase involves:

- **A.** Defining project scope
- **B.** Creating project schedule
- **C.** Implementing the project plan
- **D.** Evaluating project success

**Answer:** **C** (Implementing the project plan)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0142`*

### 143. The main difference between CPM and PERT is:

- **A.** CPM uses networks while PERT uses bar charts
- **B.** CPM is for construction projects while PERT is for research projects
- **C.** CPM uses deterministic time estimates while PERT uses probabilistic time estimates
- **D.** CPM focuses on cost while PERT focuses on time

**Answer:** **C** (CPM uses deterministic time estimates while PERT uses probabilistic time estimates)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0143`*

### 144. Float in project scheduling refers to:

- **A.** The time an activity can be delayed without delaying the project
- **B.** The time required to complete an activity
- **C.** The cost of an activity
- **D.** The resources required for an activity

**Answer:** **A** (The time an activity can be delayed without delaying the project)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0144`*

### 145. Resource smoothing aims to:

- **A.** Reduce project duration
- **B.** Reduce resource fluctuations without changing project duration
- **C.** Increase resource utilization
- **D.** Reduce project cost

**Answer:** **B** (Reduce resource fluctuations without changing project duration)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0145`*

### 146. A Work Breakdown Structure (WBS) is used to:

- **A.** Assign responsibilities to team members
- **B.** Schedule project activities
- **C.** Decompose the project into manageable components
- **D.** Estimate project costs

**Answer:** **C** (Decompose the project into manageable components)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0146`*

### 147. Project control involves:

- **A.** Taking corrective action when deviations occur
- **B.** Creating the project plan
- **C.** Defining project objectives
- **D.** Selecting project team members

**Answer:** **A** (Taking corrective action when deviations occur)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0147`*

### 148. Risk management strategies include:

- **A.** Risk avoidance
- **B.** Risk transfer
- **C.** Risk mitigation
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0148`*

### 149. Project financing through equity means:

- **A.** Borrowing money from banks
- **B.** Selling ownership shares in the project
- **C.** Using government grants
- **D.** Using retained earnings

**Answer:** **B** (Selling ownership shares in the project)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0149`*

### 150. The bidding process in tenders typically includes:

- **A.** Invitation to bid
- **B.** Bid submission
- **C.** Bid evaluation
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0150`*

### 151. A fixed-price contract places the risk of cost overruns on:

- **A.** The client
- **B.** The contractor
- **C.** Both client and contractor equally
- **D.** Neither client nor contractor

**Answer:** **B** (The contractor)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0151`*

### 152. Environmental considerations in engineering projects include:

- **A.** Impact assessment
- **B.** Mitigation measures
- **C.** Compliance with regulations
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0152`*

### 153. Professional ethics for engineers requires:

- **A.** Prioritizing profit over safety
- **B.** Disclosing confidential information
- **C.** Practicing only in areas of competence
- **D.** Accepting bribes for contract awards

**Answer:** **C** (Practicing only in areas of competence)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0153`*

### 154. Occupational health and safety measures in engineering projects include:

- **A.** Personal protective equipment
- **B.** Safety training
- **C.** Hazard identification
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0154`*

### 155. The Nepal Engineering Council registration is:

- **A.** Optional for practicing engineers
- **B.** Required only for government engineers
- **C.** Required for all practicing engineers
- **D.** Required only for foreign engineers

**Answer:** **C** (Required for all practicing engineers)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0155`*

### 156. First angle projection is commonly used in:

- **A.** USA
- **B.** Europe and Asia
- **C.** Australia
- **D.** Africa

**Answer:** **B** (Europe and Asia)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0156`*

### 157. Which of the following is NOT a section in engineering drawings?

- **A.** Full section
- **B.** Half section
- **C.** Revolved section
- **D.** Inverted section

**Answer:** **D** (Inverted section)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0157`*

### 158. The time value of money concept recognizes that:

- **A.** Money loses value over time due to inflation
- **B.** A rupee today is worth more than a rupee in the future
- **C.** Money should always be invested for maximum returns
- **D.** Future cash flows are more valuable than present cash flows

**Answer:** **B** (A rupee today is worth more than a rupee in the future)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0158`*

### 159. The discount rate in project cash flow analysis represents:

- **A.** Inflation rate
- **B.** Bank interest rate
- **C.** Required rate of return
- **D.** Tax rate

**Answer:** **C** (Required rate of return)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0159`*

### 160. The declining balance depreciation method:

- **A.** Depreciates an asset more in early years
- **B.** Depreciates an asset equally each year
- **C.** Depreciates an asset more in later years
- **D.** Does not depreciate the asset

**Answer:** **A** (Depreciates an asset more in early years)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0160`*

### 161. Project milestones are:

- **A.** Regular progress meetings
- **B.** Significant points or events in the project
- **C.** Project team members
- **D.** Project risks

**Answer:** **B** (Significant points or events in the project)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0161`*

### 162. The critical path in a project network:

- **A.** Has the most activities
- **B.** Has zero float
- **C.** Has the highest cost
- **D.** Has the most resources

**Answer:** **B** (Has zero float)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0162`*

### 163. A project baseline is:

- **A.** The initial approved project plan
- **B.** The final project outcome
- **C.** The project budget
- **D.** The project schedule

**Answer:** **A** (The initial approved project plan)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0163`*

### 164. Earned Value Management (EVM) is used to:

- **A.** Hire project team members
- **B.** Measure project performance
- **C.** Create project schedules
- **D.** Identify project risks

**Answer:** **B** (Measure project performance)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0164`*

### 165. A Request for Proposal (RFP) is:

- **A.** A document asking for project funding
- **B.** A document soliciting bids from potential contractors
- **C.** A document requesting project approval
- **D.** A document requesting project changes

**Answer:** **B** (A document soliciting bids from potential contractors)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0165`*

### 166. Sustainable engineering practices include:

- **A.** Minimizing resource use
- **B.** Reducing waste
- **C.** Using renewable energy
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0166`*

### 167. The Nepal Engineering Council Act was enacted in:

- **A.** 1990
- **B.** 1999
- **C.** 2005
- **D.** 2010

**Answer:** **B** (1999)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0167`*

### 168. Which of the following is NOT a requirement for NEC registration?

- **A.** Engineering degree
- **B.** Professional experience
- **C.** Passing the registration exam
- **D.** Political affiliation

**Answer:** **D** (Political affiliation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0168`*

### 169. Change management in projects involves:

- **A.** Identifying changes
- **B.** Evaluating changes
- **C.** Implementing approved changes
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0169`*

### 170. In computer engineering projects, which of the following is most important for technical documentation?

- **A.** Fancy graphics
- **B.** Clear diagrams and specifications
- **C.** Length of the document
- **D.** Use of technical jargon

**Answer:** **B** (Clear diagrams and specifications)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0170`*

### 171. When managing a software development project, which scheduling method is most appropriate for handling uncertain task durations?

- **A.** Gantt chart
- **B.** CPM
- **C.** PERT
- **D.** Bar chart

**Answer:** **C** (PERT)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0171`*

### 172. Third angle projection is commonly used in:

- **A.** USA
- **B.** Europe
- **C.** Asia
- **D.** Africa

**Answer:** **A** (USA)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0172`*

### 173. The straight-line depreciation method:

- **A.** Depreciates an asset more in early years
- **B.** Depreciates an asset equally each year
- **C.** Depreciates an asset more in later years
- **D.** Does not depreciate the asset

**Answer:** **B** (Depreciates an asset equally each year)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0173`*

### 174. Cash flow increase or decrease in constant amount is

- **A.** Geometric gradient series
- **B.** Uniform cash flow
- **C.** Uniform gradient series
- **D.** Series cash flow

**Answer:** **C** (Uniform gradient series)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0174`*

### 175. First chart analysis used in project management is

- **A.** Bar chart
- **B.** Milestone chart
- **C.** PERT
- **D.** Linked Bar Chart

**Answer:** **A** (Bar chart)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0175`*

### 176. A property fetches Rs.9000/- deduction of all outgoings. If the rate of interest is 10% per annum the capitalized value of the property is...

- **A.** Rs. 9,000
- **B.** Rs. 90,000
- **C.** Rs.1,90,000
- **D.** Rs.1,12,500

**Answer:** **B** (Rs. 90,000)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0176`*

### 177. Which is not not the characteristic of professionalism?

- **A.** Competence
- **B.** Individualism growth
- **C.** Integrity
- **D.** Accountability

**Answer:** **B** (Individualism growth)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0177`*

### 178. Where the bids are to be evaluated on technical and financial grounds and price is taken into account after technical evaluation, the bidding process used is

- **A.** Single stage one envelope procedure
- **B.** Single stage double envelope
- **C.** Two stage bidding procedure
- **D.** Two stage two envelope bidding procedure

**Answer:** **B** (Single stage double envelope)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0178`*

### 179. A regular cone is placed on V.P on its base a section plane is parallel to H.P and section plane is 2 cm away from the axis the section will be

- **A.** ellipse
- **B.** hyperbola
- **C.** circle
- **D.** triangle

**Answer:** **B** (hyperbola)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0179`*

### 180. According to NEC, what is the definition of the Engineering Profession?

- **A.** means the profession to be practiced by the engineers who have acquired technical knowledge and skills in the subjects
- **B.** means the profession to be practiced by the sub engineers and engineers who have acquired technical knowledge and skills in the subjects
- **C.** means the profession to be practiced by the engineering professionals who have acquired technical knowledge and skills in the subjects
- **D.** means the profession to be practiced by anyone who have acquired technical knowledge and skills in the subjects

**Answer:** **A** (means the profession to be practiced by the engineers who have acquired technical knowledge and skills in the subjects)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0180`*

### 181. If an ant moves radially outward while the circle is moving in circular motion, the locus of the ant will be:

- **A.** A circle
- **B.** A spiral
- **C.** A straight line
- **D.** An ellipse

**Answer:** **B** (A spiral)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0181`*

### 182. Which of the statements below is false?

- **A.** The NPV decision criterion is true when all projects are independent and the company has a sufficient source of funds to accept all positive NPV projects.
- **B.** Projects are mutually exclusive if picking one project eliminates the ability to pick the other project
- **C.** two projects are mutually exclusive if the acceptance of one project has no bearing on the acceptance or rejection of the other project
- **D.** If a company has constrained capital, then it can only take on a limited number of projects

**Answer:** **C** (two projects are mutually exclusive if the acceptance of one project has no bearing on the acceptance or rejection of the other project)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0182`*

### 183. Insurance of Risk of labor for a contractor is

- **A.** Risk acceptance
- **B.** Risk mitigation
- **C.** Risk transference
- **D.** Risk segregation

**Answer:** **C** (Risk transference)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0183`*

### 184. A Public-private partnership is a partnership between

- **A.** Public and private sector company
- **B.** Government and private-sector company
- **C.** Government and Non-Governmental Organizations (NGOS)
- **D.** Private companies and International organizations

**Answer:** **B** (Government and private-sector company)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0184`*

### 185. The value the owner sells the property for less than the market value is called?

- **A.** Book Value
- **B.** Market Value
- **C.** Salvage Value
- **D.** Distress Value

**Answer:** **D** (Distress Value)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0185`*

### 186. Which is not the scope of NEC?

- **A.** Accreditation of certificates of academic qualifications
- **B.** Preparing questions for engineering bodies
- **C.** Recognition of the academic institutions
- **D.** Licensing (Registration) of Engineers

**Answer:** **B** (Preparing questions for engineering bodies)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0186`*

### 187. NEC can be dissolved by the government if

- **A.** Council has failed to exercise the powers conferred to it.
- **B.** Council abused the powers or excercised more power than those conferred to it.
- **C.** It fails to adhere with the standards of NEC Act 2055.
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0187`*

### 188. Determining present value of property is:

- **A.** Valuation
- **B.** Selling price
- **C.** Depreciation
- **D.** None of the above

**Answer:** **A** (Valuation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0188`*

### 189. The return rate given to the investor can be represented by

- **A.** MARR
- **B.** IRR
- **C.** ERR
- **D.** NPV

**Answer:** **B** (IRR)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0189`*

### 190. Vulnerability analysis is done which phase:

- **A.** Mitigation
- **B.** Preparedness
- **C.** Rehabilitation
- **D.** All

**Answer:** **B** (Preparedness)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0190`*

### 191. If in contract occur a fraudulent practice, without consent then contract is called

- **A.** Valid
- **B.** Void
- **C.** Voidable
- **D.** Null

**Answer:** **C** (Voidable)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0191`*

### 192. The Depreciation remains constant according to which method?

- **A.** Sum of years digit Method
- **B.** Units of production
- **C.** Declining Balance Method
- **D.** Straight Line Method

**Answer:** **D** (Straight Line Method)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0192`*

### 193. Which of the following is not intellectual property right

- **A.** Trademark
- **B.** Birthmark
- **C.** Patent right
- **D.** Copyright

**Answer:** **B** (Birthmark)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0193`*

### 194. Chairperson of Labor board advisory

- **A.** Director of labor department
- **B.** Ministry Of Labour, Employment and Social Security
- **C.** Secretary of labor department
- **D.** Specialist in related field

**Answer:** **B** (Ministry Of Labour, Employment and Social Security)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0194`*

### 195. If you have two projects to choose from, and you can only select one at a time, which term best describes this scenario?

- **A.** Mutually exclusive
- **B.** Independent
- **C.** Dependent
- **D.** Contingent

**Answer:** **A** (Mutually exclusive)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0195`*

### 196. The minimum value of benefit-cost ratio for the selection of any project should be

- **A.** less than one
- **B.** one
- **C.** greater than one
- **D.** none of the above

**Answer:** **C** (greater than one)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0196`*

### 197. What percent of the total budget is allocated for office management in construction projects?

- **A.** 2.5%
- **B.** 4%
- **C.** 10%
- **D.** 12%

**Answer:** **B** (4%)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0197`*

### 198. Which of the following is not an essential element of society?

- **A.** Definite boundary
- **B.** Co-operation
- **C.** Inter-dependency
- **D.** Likeness

**Answer:** **A** (Definite boundary)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0198`*

### 199. An ant starts from the top of the rim of the cylindrical section of pipe and reaches a point directly below its starting point after making three complete revolutions around the pipe. The path traced by ant viewed from top is

- **A.** Helical
- **B.** Spiral
- **C.** Circular
- **D.** Straight line

**Answer:** **C** (Circular)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0199`*

### 200. A revised estimate is prepared when original sanctioned detail estimate exceeds by

- **A.** 2.5%
- **B.** 5%
- **C.** 7.5%
- **D.** 10%

**Answer:** **B** (5%)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0200`*

### 201. The time by which activity completion time can be delayed without affecting the start of succeeding activities is

- **A.** Total Float
- **B.** Interfering Float
- **C.** Free Float
- **D.** Independent Float

**Answer:** **C** (Free Float)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0201`*

### 202. Number of meeting of NEC

- **A.** Four times in a year
- **B.** Three times in a year
- **C.** Two times in a year
- **D.** Six times in a year

**Answer:** **A** (Four times in a year)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0202`*

### 203. For project to be feasible SPI and CPI value should be

- **A.** Less than 1
- **B.** Greater than 1
- **C.** Equal to 1
- **D.** Zero

**Answer:** **B** (Greater than 1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0203`*

### 204. In a project equal investment is done for future value then it is called

- **A.** Future investment
- **B.** Capital recovery
- **C.** Sinking fund
- **D.** All of the above

**Answer:** **C** (Sinking fund)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0204`*

### 205. Foreign Engineers are kept in which category?

- **A.** Category A
- **B.** Category B
- **C.** Category C
- **D.** Category D

**Answer:** **C** (Category C)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0205`*

### 206. When was the NEC Act published in the gazette?

- **A.** 2055/11/27
- **B.** 2079/5/5
- **C.** 2066/6/23
- **D.** 2075/11/19

**Answer:** **A** (2055/11/27)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0206`*

### 207. Which of the following scales is a reducing scale?

- **A.** 1:5
- **B.** 10:1
- **C.** 2:1
- **D.** 1:1

**Answer:** **A** (1:5)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0207`*

### 208. Liquidated damage refers to

- **A.** Damage of walls, plasters and paints due to gushing of liquid or rain
- **B.** Penalty cost to rectify dampness in the buildings
- **C.** Penalty cost rectify substandard quality of work
- **D.** Penalty of delaying the work beyond agreed date

**Answer:** **D** (Penalty of delaying the work beyond agreed date)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0208`*

### 209. The money deposited by the successful bidder is called...

- **A.** Bid bond
- **B.** Performance security
- **C.** Bid security
- **D.** Earnest money

**Answer:** **B** (Performance security)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0209`*

### 210. ualification required to register as General Engineer?

- **A.** Bachelor in engineering
- **B.** Master's degree
- **C.** Diploma in engineering along with 3 years of work experience
- **D.** All of the above

**Answer:** **A** (Bachelor in engineering)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0210`*

### 211. Obsolescence in technology is which category of depreciation

- **A.** Functional degradation
- **B.** Physical depreciation
- **C.** Liquidity
- **D.** Distress

**Answer:** **A** (Functional degradation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0211`*

### 212. R in dimensioning represents

- **A.** Diameter in dimensioning
- **B.** Radius
- **C.** Runoff coefficient
- **D.** Integers

**Answer:** **B** (Radius)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0212`*

### 213. Nepal Engineers Association is

- **A.** Government body to support NEC
- **B.** Independent organization of Nepalese engineers
- **C.** Private body which works for betterment of Engineers
- **D.** Non-government organization

**Answer:** **B** (Independent organization of Nepalese engineers)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0213`*

### 214. EPC stands for

- **A.** Engineering, Procurement and Construction
- **B.** Engineering, Procurement and Contract
- **C.** Economic, Profit and Cost
- **D.** All of the above

**Answer:** **A** (Engineering, Procurement and Construction)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0214`*

### 215. The process of determining the fair price, or value is

- **A.** Depreciation
- **B.** Inflation
- **C.** Valuation
- **D.** All of the above

**Answer:** **C** (Valuation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0215`*

### 216. Completion of an activity on CPM network diagram, is generally known

- **A.** Event
- **B.** Node
- **C.** Connector
- **D.** All of the above

**Answer:** **A** (Event)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0216`*

### 217. CPM is

- **A.** Event oriented
- **B.** Activity oriented
- **C.** Both
- **D.** None

**Answer:** **B** (Activity oriented)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0217`*

### 218. First chairman of Nepal Engineering Council is

- **A.** Er. Ram babu Sharma
- **B.** Er. Padam Bahadur Shahi
- **C.** Er. Shiva Mangal Giri
- **D.** Er. Ajaya Kumar Jha

**Answer:** **A** (Er. Ram babu Sharma)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0218`*

### 219. In third angle projection, the object is imagined to be placed

- **A.** Below H.P, behind V.P
- **B.** Above H.P, behind V.P
- **C.** Above H.P, in front of V.P
- **D.** Below H.P. in front of V.P

**Answer:** **A** (Below H.P, behind V.P)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0219`*

### 220. The area of A0 size paper is

- **A.** 0.25 m2
- **B.** 0.5 m2
- **C.** 0.75 m2
- **D.** 1 m2

**Answer:** **D** (1 m2)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0220`*

### 221. Initial work and construction lines are drawn using pencil.

- **A.** 3H
- **B.** 4H
- **C.** H
- **D.** 2H

**Answer:** **D** (2H)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0221`*

### 222. If an Isometric drawing is made use of an Isometric scale, then the drawings are called

- **A.** Isometric projection
- **B.** Isometric View
- **C.** Isometric perception
- **D.** Orthographic View

**Answer:** **A** (Isometric projection)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0222`*

### 223. What is a critical path?

- **A.** Path that operates from the starting node to end node.
- **B.** It is a mixture of all the paths
- **C.** It is the longest path
- **D.** It is the shortest path

**Answer:** **C** (It is the longest path)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0223`*

### 224. A debenture

- **A.** is a long-term loan
- **B.** does not require security
- **C.** is a short-term loan
- **D.** both (a) & (b)

**Answer:** **A** (is a long-term loan)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0224`*

### 225. Which of the following is an enlarging factor?

- **A.** 1:1
- **B.** 5:1
- **C.** 1:5
- **D.** None of these

**Answer:** **B** (5:1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0225`*

### 226. In resource leveling, which of the following is constraint?

- **A.** Time
- **B.** Money
- **C.** Resources
- **D.** Both time and resources

**Answer:** **A** (Time)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0226`*

### 227. For increment increase analysis, initial investment must be

- **A.** Maximum
- **B.** Average
- **C.** Minimum
- **D.** Zero

**Answer:** **C** (Minimum)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0227`*

### 228. Which of the following is a characteristic of a profession?

- **A.** It enjoys a high level of public trust and condense.
- **B.** It is organized into associations.
- **C.** There are published authoritative performance and ethical standards.
- **D.** All of the above are characteristics of a profession.

**Answer:** **D** (All of the above are characteristics of a profession.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0228`*

### 229. IRR is calculated

- **A.** When NPV is less than zero
- **B.** When NPV is more than zero
- **C.** When NPV is equal to zero
- **D.** When NPV equal to MARR

**Answer:** **C** (When NPV is equal to zero)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0229`*

### 230. Which method of project planning was invented first?

- **A.** Bar chart
- **B.** Milestone chart
- **C.** CPM
- **D.** PERT

**Answer:** **A** (Bar chart)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0230`*

### 231. In Incremental analysis, which project is selected as a base alternative?

- **A.** Project having lower investment
- **B.** Project having higher investment
- **C.** Any one of these
- **D.** None of these

**Answer:** **A** (Project having lower investment)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0231`*

### 232. The ratio obtained by dividing 'quick assets' by current liabilities is called

- **A.** Turnover ratio
- **B.** Acid test ratio
- **C.** Solvency ratio
- **D.** None of these

**Answer:** **B** (Acid test ratio)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0232`*

### 233. If part of contract work is assigned to another party, it is called

- **A.** Sub-contracting
- **B.** Joint venture
- **C.** Both
- **D.** None of these

**Answer:** **A** (Sub-contracting)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0233`*

### 234. Which is the first stage in a project formulation?

- **A.** Planning
- **B.** Setting objectives
- **C.** Controlling
- **D.** Evaluating

**Answer:** **B** (Setting objectives)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0234`*

### 235. Salvage value is defined as:

- **A.** value of dismantled materials of a property at the end of its utility period
- **B.** estimated value of a built-up property at the end of its useful life without being dismantled
- **C.** value of the property shown in the account book in that particular year
- **D.** present value of a property considering it to be replaced at the current market rates

**Answer:** **B** (estimated value of a built-up property at the end of its useful life without being dismantled)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0235`*

### 236. In which of the following, minimum value is taken?

- **A.** Forward pass
- **B.** Backward pass
- **C.** Both
- **D.** None of the above

**Answer:** **B** (Backward pass)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0236`*

### 237. Nepal Government handed over the fast-track project to Nepal Army. After handing in, what type of contract was it

- **A.** BOT
- **B.** BOOT
- **C.** Build and Design
- **D.** Build, Design, Procurement, Subcontracting and all works

**Answer:** **B** (BOOT)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0237`*

### 238. Which is not a professional engineering body?

- **A.** Nepal Engineering Association (NEA)
- **B.** Society of Electrical & Electronics Association (SEEN)
- **C.** Society of Public Health Engineers Nepal (SOPHEN)
- **D.** Society of Consulting Architectural & Engineering Firms (SCAEF)

**Answer:** **B** (Society of Electrical & Electronics Association (SEEN))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0238`*

### 239. Symbol for Centerline is

- **A.** Continuous Thin Line
- **B.** Thin Chain Line
- **C.** Thick or Thin Dashed Line
- **D.** Continuous Thick Line

**Answer:** **B** (Thin Chain Line)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0239`*

### 240. Number of female members in NEC committee 2079 is

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**Answer:** **A** (1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0240`*

### 241. In which phase, detailed risk analysis is done?

- **A.** Feasibility study
- **B.** Planning phase
- **C.** Evaluation phase
- **D.** Implementation phase

**Answer:** **B** (Planning phase)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0241`*

### 242. Project performance consists of

- **A.** Time
- **B.** Cost
- **C.** Quality
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0242`*

### 243. The techniques for free hand sketch to drawing circle is

- **A.** Fixing a fixed point and arc
- **B.** Fixing the perimeter
- **C.** Fixing the radius only
- **D.** None of the above

**Answer:** **A** (Fixing a fixed point and arc)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0243`*

### 244. For a financial institution the most important study of a project to be taken for risks management is

- **A.** Appraisal
- **B.** Environmental and social
- **C.** Technical
- **D.** Financial and economical

**Answer:** **A** (Appraisal)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0244`*

### 245. A Milestone chart

- **A.** Shows the interdependencies of various jobs
- **B.** Depicts the delay of jobs, if any
- **C.** Points outgoing ahead of schedule of jobs, if any
- **D.** None of these

**Answer:** **D** (None of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0245`*

### 246. The technique for establishing and maintaining priorities among the various jobs of a project, is known

- **A.** Event flow scheduling technique
- **B.** Critical ratio scheduling
- **C.** Slotting technique for scheduling
- **D.** Short interval scheduling

**Answer:** **B** (Critical ratio scheduling)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0246`*

### 247. If initial investment for a machine is Rs 10000 and depreciation amount per year is Rs 1600, then calculate the book value at the end of 5 years.

- **A.** Rs 1500
- **B.** Rs 2000
- **C.** Rs 2500
- **D.** Rs 8000

**Answer:** **B** (Rs 2000)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0247`*

### 248. Who is the 1st registrar of NEC?

- **A.** Bindeshwar Yadav
- **B.** Padma Bahadur Shahi
- **C.** Shiwa Mangal Giri
- **D.** Hari Bahadur Darlami

**Answer:** **A** (Bindeshwar Yadav)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0248`*

### 249. Which of the following is true about Dummy?

- **A.** It doesn't consume resources.
- **B.** It doesn't have a head and tail event.
- **C.** It can be added anywhere on the network.
- **D.** It simplifies the network.

**Answer:** **A** (It doesn't consume resources.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0249`*

### 250. The assessment done by the implementing agency to check the eligibility of firms to carry out contracts.

- **A.** Pre-qualification
- **B.** Tender-assessment
- **C.** Post-Qualification
- **D.** Contract assessment

**Answer:** **A** (Pre-qualification)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0250`*

### 251. The size of the letter means the

- **A.** thickness
- **B.** height
- **C.** length
- **D.** Width

**Answer:** **B** (height)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0251`*

### 252. The top view of orthographic drawing lies on

- **A.** HP
- **B.** VP
- **C.** pp
- **D.** All

**Answer:** **A** (HP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0252`*

### 253. Non-Nepali Engineer definition according to NEC

- **A.** Non-Nepali engineer working under engineering institutions.
- **B.** Nepali engineer working abroad.
- **C.** Freelancer engineer
- **D.** Nepali engineer working under engineering institutions

**Answer:** **A** (Non-Nepali engineer working under engineering institutions.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0253`*

### 254. In which phase of the project most of the money and manpower are required?

- **A.** Initiation phase
- **B.** Planning phase
- **C.** Execution phase
- **D.** Closing phase

**Answer:** **C** (Execution phase)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0254`*

### 255. Which of the following is not the function of NEC?

- **A.** Prepare and implement the policy, plan and programmes
- **B.** Recognize the academic institutions.
- **C.** Opening the college
- **D.** To prescribe the basic conditions of student admission

**Answer:** **C** (Opening the college)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0255`*

### 256. Sinking fund is

- **A.** The fund for rebuilding a structure when its economic life is over
- **B.** Raised to meet maintenance costs
- **C.** The total sum to be paid to the municipal authorities by the tenants
- **D.** A part of the money kept in reserve for providing additional structures and structural modifications

**Answer:** **A** (The fund for rebuilding a structure when its economic life is over)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0256`*

### 257. Variability in the rate of return is known as

- **A.** Return
- **B.** Risk
- **C.** Interest
- **D.** Volatility

**Answer:** **B** (Risk)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0257`*

### 258. Resource smoothing is

- **A.** An optimization and economical utilization of resources
- **B.** An adjustment of resources without affecting project duration
- **C.** A gradual increase in resources
- **D.** A gradual decrease in resources

**Answer:** **B** (An adjustment of resources without affecting project duration)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0258`*

### 259. What is the definition of mitigation in the context of risk management?

- **A.** The process of identifying and assessing potential risks
- **B.** The complete elimination of all risks within a system
- **C.** The implementation of strategies to reduce the impact or likelihood of identified risks
- **D.** The transfer of risks to external parties through insurance

**Answer:** **C** (The implementation of strategies to reduce the impact or likelihood of identified risks)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0259`*

### 260. What type of sketch shows the front in true shape?

- **A.** Isometric
- **B.** Perspective
- **C.** Oblique
- **D.** Axonometric

**Answer:** **C** (Oblique)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0260`*

### 261. How much % new college should score at least to get temporary affiliation form NEC?

- **A.** 50%
- **B.** 60%
- **C.** 70%
- **D.** 80%

**Answer:** **B** (60%)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0261`*

### 262. What is the inclination of inclined lettering?

- **A.** 75 degree
- **B.** 65 degree
- **C.** 45 degree
- **D.** 85 degree

**Answer:** **A** (75 degree)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0262`*

### 263. The aspect ratio of a letter refers to the ratio of its

- **A.** height to its width
- **B.** width to height
- **C.** length to width
- **D.** width to length

**Answer:** **A** (height to its width)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0263`*

### 264. Professional codes of conduct issued by Nec have

- **A.** 8 articles
- **B.** 6 articles
- **C.** 7 articles
- **D.** 11 article

**Answer:** **D** (11 article)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0264`*

### 265. Capital budgeting is

- **A.** Reversible
- **B.** Unimportant
- **C.** Irreversible
- **D.** All of the above

**Answer:** **C** (Irreversible)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0265`*

### 266. In PERT analysis, the time estimates of activities and probability of their occurrence follow.

- **A.** Normal distribution curve
- **B.** Poisson's distribution curve
- **C.** Beta distribution curve
- **D.** None of the above

**Answer:** **C** (Beta distribution curve)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0266`*

### 267. The President of NEA is an office member in which council.

- **A.** NEC
- **B.** SONA
- **C.** SCAFF
- **D.** NPC

**Answer:** **A** (NEC)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0267`*

### 268. What is the indication for the upward and downward direction of cash flow diagram?

- **A.** Upward= positive cash flow, downward = negative cash flow
- **B.** Upward= inflows, downward = outflows
- **C.** Upward income, downward = expenses
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0268`*

### 269. Which one is incorrect

- **A.** Arrow from left to right in scale
- **B.** Tail of arrow indicates start of activity
- **C.** Head of arrow indicates end of activity
- **D.** Each activity consume time

**Answer:** **A** (Arrow from left to right in scale)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0269`*

### 270. Minimum time period allocated by GoN For formation of new council after the dissolution of current NEC is

- **A.** 3 month
- **B.** 6 month
- **C.** 9 month
- **D.** 1 year

**Answer:** **A** (3 month)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0270`*

### 271. Number of code of conduct in NEC included in 2079 BS updated

- **A.** 5
- **B.** 8
- **C.** 11
- **D.** 13

**Answer:** **C** (11)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0271`*

### 272. The relation between total float, free float and interfering float is

- **A.** Interfering Float = Total Float + Free Float
- **B.** Interfering Float = Total Float - Free Float
- **C.** Interfering Float = Total Float - Free Float- Duration
- **D.** Free Float Total Float+Interfering Float

**Answer:** **B** (Interfering Float = Total Float - Free Float)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0272`*

### 273. As the benefit cost ratio of a project increases the attractiveness of the project increases. But the minimum value of benefit cost ratio should be ....... for acceptance of the project.

- **A.** less than one
- **B.** one
- **C.** greater than one
- **D.** none of the above

**Answer:** **B** (one)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0273`*

### 274. The rules of Ethics are also called as a

- **A.** Rules
- **B.** Law
- **C.** Responsibility
- **D.** None of the above

**Answer:** **B** (Law)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0274`*

### 275. Which of the following statement(s) is/are incorrect? (i) Earliest start of an activity is the early event time of the node it leaves. (ii) Latest finish of an activity is the late event time of the node it enters. (iii) Latest start of an activity is its latest finish minus its duration

- **A.** Only (i)
- **B.** (i) and (ii)
- **C.** (ii) and (iii)
- **D.** None

**Answer:** **D** (None)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0275`*

### 276. Pick up the incorrect statement from the following:

- **A.** The activity is the time-consuming part of a project
- **B.** The beginning and end of a job, are called events
- **C.** The activity which consumes maximum time, is called a node
- **D.** Logically and sequentially connected activities and events form a network

**Answer:** **C** (The activity which consumes maximum time, is called a node)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0276`*

### 277. Risk management is a process that includes

- **A.** Hazard identification
- **B.** Interactive exchange of information and opinions
- **C.** Hazard characterization
- **D.** Evaluation of policy alternatives

**Answer:** **D** (Evaluation of policy alternatives)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0277`*

### 278. The estimated time Te can be found if To. Tp and Tm are given in PERT activity as

- **A.** Te=(To+Tp+2 Tm)/6
- **B.** Te=(2To+2Tp+4 Tm)/6
- **C.** Te=(To+4Tp+Tm)/6
- **D.** Te=(To+Tp+4 Tm)/6

**Answer:** **D** (Te=(To+Tp+4 Tm)/6)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0278`*

### 279. The minimum qualification of general engineer required to register in Nepal Engineering council is

- **A.** Bachelor's Degree
- **B.** Diploma
- **C.** Masters Degree
- **D.** Bachelor's Degree along with two years of work experience

**Answer:** **A** (Bachelor's Degree)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0279`*

### 280. ualification of vice chairman of Nepal Engineering Council is

- **A.** B.E+15 years of experience
- **B.** M.E+7 years of experience
- **C.** B.E+7 years of experience
- **D.** B.E+10 years of experience

**Answer:** **D** (B.E+10 years of experience)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0280`*

### 281. Paper is designated by which letter?

- **A.** A
- **B.** B
- **C.** C
- **D.** D

**Answer:** **A** (A)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0281`*

### 282. Which of the following best defines free float?

- **A.** The total amount of time a task can be delayed without affecting the final project delivery date
- **B.** The amount of time a task can be delayed without impacting other tasks in the path
- **C.** both a. and b.
- **D.** Neither a. nor b.

**Answer:** **B** (The amount of time a task can be delayed without impacting other tasks in the path)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0282`*

### 283. What term denotes reduction of risk to a threshold level?

- **A.** mitigation
- **B.** acceptance
- **C.** transfer
- **D.** none of the above

**Answer:** **A** (mitigation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0283`*

### 284. How many categories of NEA memberships are there?

- **A.** 3
- **B.** 5
- **C.** 7
- **D.** 2

**Answer:** **A** (3)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0284`*

### 285. Sealed quotations are used for projects up to?

- **A.** 20 million
- **B.** 2 million
- **C.** 1 million
- **D.** 5 million

**Answer:** **B** (2 million)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0285`*

### 286. If the EST=5 LST=7, and duration =1, then what is TF?

- **A.** 2
- **B.** 0
- **C.** 1
- **D.** 3

**Answer:** **A** (2)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0286`*

### 287. Who appoints the chairman of NEC?

- **A.** the Government of Nepal
- **B.** the President of Nepal
- **C.** ministry of home affairs
- **D.** the supreme court

**Answer:** **A** (the Government of Nepal)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0287`*

### 288. Given a Gumbel's distribution with mu=0 and beta= 1, find the probability that X is less than or equal to 2.

- **A.** 0.873
- **B.** 0.564
- **C.** 1.124
- **D.** 0.665

**Answer:** **A** (0.873)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0288`*

### 289. Formula of SPI is?

- **A.** BCWP/BCWS or Earned value/planned value
- **B.** ACWP/BCWS or Earned value/planned value
- **C.** BCWP/ACWS or Earned value/planned value
- **D.** None of the above

**Answer:** **A** (BCWP/BCWS or Earned value/planned value)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0289`*

### 290. We can not draw an angle using a set square?

- **A.** 20 degree
- **B.** 15 degree
- **C.** 30 degree
- **D.** 60 degree

**Answer:** **A** (20 degree)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0290`*

### 291. Which province of Nepal has more number of Engineering colleges Recognized by NEC?

- **A.** Bagmati
- **B.** Lumbini
- **C.** Koshi
- **D.** Sudur paschim

**Answer:** **A** (Bagmati)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0291`*

### 292. The Formula for effective interest rate is?

- **A.** ieff=(1+i/n)^n-1
- **B.** ieff=(1+i/n)^n-2
- **C.** ieff=(1+1/n)^i-1
- **D.** ieff=(2+i/n)^n-1

**Answer:** **A** (ieff=(1+i/n)^n-1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0292`*

### 293. Future sum of present investing is called?

- **A.** Compounding
- **B.** Discounting
- **C.** dividing
- **D.** Adding money

**Answer:** **A** (Compounding)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0293`*

### 294. Which should be considered while selecting consultancy

- **A.** Quality,
- **B.** Quality and cost,
- **C.** cost
- **D.** All of the above

**Answer:** **B** (Quality and cost,)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0294`*

### 295. Activities P, Q, and R instantly follow activity M, and their current starting times are 12, 19, and 10. So, what is the latest finishing time for activity M?

- **A.** 11
- **B.** 10
- **C.** 18
- **D.** Cannot be determined

**Answer:** **B** (10)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0295`*

### 296. What is the Function OF Nepal Engineering Council?

- **A.** to make the profession effective by mobilizing it in a more systematic and scientific and also to register the engineers as per their qualifications
- **B.** to make the engineering profession effective by mobilizing it in a more systematic and scientific and also to register the engineers as per their qualifications
- **C.** to punish the engineering profession effective by mobilizing it in a more systematic and scientific and also to register the engineers as per their qualifications
- **D.** all of the above

**Answer:** **D** (all of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0296`*

### 297. 1st Amended of NEC act

- **A.** 2066/10/07
- **B.** 2075/11/19
- **C.** 2079/05/05
- **D.** 2076/09/06

**Answer:** **C** (2079/05/05)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0297`*

### 298. A point 'P' is above the Horizontal Plane (HP) and in front of the Vertical Plane (VP). The point is in

- **A.** First quadrant
- **B.** Second quadrant
- **C.** Third quadrant
- **D.** Fourth quadrant

**Answer:** **A** (First quadrant)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0298`*

### 299. If SPI <1, CPI<1 then which of the following is true ?

- **A.** Project is ahead of schedule and in less budget
- **B.** Project is behind the schedule and over budget
- **C.** Project is ahead of schedule and over budget
- **D.** None of the above

**Answer:** **B** (Project is behind the schedule and over budget)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0299`*

### 300. Risk in project management is defined as

- **A.** An uncertain event that, if it occurs, has a positive effect on project objectives
- **B.** An uncertain event that, if it occurs, has a negative effect on project objectives
- **C.** An uncertain event that, if it occurs, has a positive or negative effect on project objectives
- **D.** An uncertain event that do not have any effect on project objectives

**Answer:** **C** (An uncertain event that, if it occurs, has a positive or negative effect on project objectives)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0300`*

### 301. In National Competitive bidding, notice shall be published in national newspaper by giving a period of at least

- **A.** 15 days
- **B.** 30 days
- **C.** 35 days
- **D.** 45 days

**Answer:** **B** (30 days)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0301`*

### 302. NEC Submit its report to ...

- **A.** Government of Nepal
- **B.** Prime minister office
- **C.** Ministry of physical infrastructure
- **D.** All of the above

**Answer:** **A** (Government of Nepal)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0302`*

### 303. Which one of the following is the example of a regulatory body?

- **A.** Company Act
- **B.** Intellectual Property Right
- **C.** Building Codes and Bylaws
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0303`*

### 304. The optimistic time is 15 days and pessimistic time is 30 days then standard deviation of project is

- **A.** 2.9
- **B.** 2.6
- **C.** 2.5
- **D.** 2.1

**Answer:** **C** (2.5)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0304`*

### 305. Activities A, B, and C are the immediate predecessors for Y activity. If the earliest finishing time for the three activities are 12, 15, and 10, then what will be the earliest starting time for Y?

- **A.** 10
- **B.** 15
- **C.** 12
- **D.** Cannot be determined

**Answer:** **B** (15)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0305`*

### 306. If the nominal rate of interest is 10% per annum and there is quarterly compounding, the effective rate of interest will be:

- **A.** 10% per annum
- **B.** 10.10 per annum
- **C.** 10.25%per annum
- **D.** 10.38% per annum

**Answer:** **D** (10.38% per annum)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0306`*

### 307. The minimum qualification of registrar of NEC is

- **A.** Bachelor's degree + 10 years' experience
- **B.** Bachelor's degree + 15 years' experience
- **C.** Bachelor's degree + 20 years' experience
- **D.** Bachelor's degree + 7 years' experience

**Answer:** **A** (Bachelor's degree + 10 years' experience)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0307`*

### 308. Which of the following involves continuous betterment in planning and detailing with time?

- **A.** Project enhancement
- **B.** Progressive rehabilitation
- **C.** Progressive elaboration
- **D.** Continuous improvement

**Answer:** **C** (Progressive elaboration)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0308`*

### 309. According to labor act, the maximum working hour in a day is

- **A.** 5 hours
- **B.** 7 hours
- **C.** 8 hours
- **D.** 12 hours

**Answer:** **C** (8 hours)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0309`*

### 310. NEA is founded under which act?

- **A.** NEC act 2055.
- **B.** NEA act 1962
- **C.** Social Service Act of the Government of Nepal.
- **D.** All of the above

**Answer:** **C** (Social Service Act of the Government of Nepal.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0310`*

### 311. uality and workmanship in construction projects are defined in:

- **A.** Construction drawings
- **B.** Estimate
- **C.** Specifications
- **D.** Bill of quantities (BOQ)

**Answer:** **C** (Specifications)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0311`*

### 312. As per NEC Act (Amended 2079), section 30(c), the punishment on violation of rules is

- **A.** 2000
- **B.** 3000
- **C.** 20000
- **D.** 25000

**Answer:** **D** (25000)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0312`*

### 313. While representing the diameter in dimensioning it is represented as

- **A.** d
- **B.** Ø
- **C.** Dia
- **D.** All of these

**Answer:** **B** (Ø)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0313`*

### 314. Nepal Engineering Council is

- **A.** Government body
- **B.** Autonomous body
- **C.** Non-Government Organization
- **D.** None of these

**Answer:** **B** (Autonomous body)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0314`*

### 315. Which of the following statements is not correct regarding CPM and PERT?

- **A.** PERT is probabilistic in nature
- **B.** CPM is probabilistic in nature
- **C.** CPM and PERT use similar terminology but were developed independently
- **D.** all of these statements are correct

**Answer:** **B** (CPM is probabilistic in nature)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0315`*

### 316. Rules and regulations of Nepal Engineering Council is approved by

- **A.** Government of Nepal
- **B.** Nepal Engineering Council
- **C.** Nepal Engineers Association
- **D.** All of these

**Answer:** **A** (Government of Nepal)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0316`*

### 317. How many times the regular inspection is done for engineering institutions provided with permanent approval ?

- **A.** Every year
- **B.** Every two years
- **C.** Twice a Year
- **D.** Every 18 months

**Answer:** **B** (Every two years)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0317`*

### 318. The width of the standard A-series drawing paper such as A4, A3, A2..... is

- **A.** 1/3 times the length of the paper
- **B.** 1/sqrt(2) times the length of the paper
- **C.** 1/2 times the length of the paper
- **D.** 1/sqrt(3) times the length of the paper

**Answer:** **B** (1/sqrt(2) times the length of the paper)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0318`*

### 319. Which formula is used to calculate the earliest finish time (EF) of an activity during the forward pass in project scheduling?

- **A.** EF=ES + Duration - 1
- **B.** EF=LF - Duration + 1
- **C.** EF=ES + Duration
- **D.** EF=LF - Duration

**Answer:** **C** (EF=ES + Duration)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0319`*

### 320. The area occupied by A2(drawing sheet) is .... times the area occupied A4(drawing sheet).

- **A.** 2
- **B.** 4
- **C.** 8
- **D.** 16

**Answer:** **B** (4)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0320`*

### 321. The side view of an object is drawn in

- **A.** Vertical plane
- **B.** Horizontal plane
- **C.** Profile plane
- **D.** Any of the above

**Answer:** **C** (Profile plane)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0321`*

### 322. The sectional plane are represented by

- **A.** Continuous thick line
- **B.** Continuous thin line
- **C.** Chain thin line
- **D.** Chain thin line having thick edges

**Answer:** **D** (Chain thin line having thick edges)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0322`*

### 323. The length: width in case of an arrowhead is

- **A.** 1:1
- **B.** 2:1
- **C.** 3:1
- **D.** 4:1

**Answer:** **C** (3:1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0323`*

### 324. The internal angle of a regular pentagon is....degree.

- **A.** 72
- **B.** 108
- **C.** 120
- **D.** 150

**Answer:** **B** (108)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0324`*

### 325. The development of cylinder is a

- **A.** Rectangle
- **B.** Circle
- **C.** Ellipse
- **D.** None of the above

**Answer:** **A** (Rectangle)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0325`*

### 326. The isometric length is .... percent of actual length.

- **A.** 61.5
- **B.** 71.5
- **C.** 81.5
- **D.** 91.5

**Answer:** **C** (81.5)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0326`*

### 327. Find the effective interest rate if 12% is compounded quarterly

- **A.** 12.23
- **B.** 12.46
- **C.** 12.69
- **D.** 12.55

**Answer:** **D** (12.55)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0327`*

### 328. If nominal rate of return is 10% per annum and annual effective rate of interest is 10.25% per annum, determine the frequency of compounding:

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**Answer:** **B** (2)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0328`*

### 329. What refers to the present worth of the cost associated with an asset for an infinite period of time?

- **A.** Annual cost
- **B.** Increment cost
- **C.** Capitalized cost
- **D.** Operating cost

**Answer:** **C** (Capitalized cost)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0329`*

### 330. The project usually completed by user committee's are

- **A.** Labour intensive projects
- **B.** Capital intensive projects
- **C.** Both (a) and (b)
- **D.** None of these

**Answer:** **A** (Labour intensive projects)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0330`*

### 331. The project financed from the financial resources of friendly donor country is called

- **A.** Joint venture project
- **B.** Bilateral project
- **C.** Multilateral project
- **D.** None of the above

**Answer:** **B** (Bilateral project)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0331`*

### 332. Fulkerson's rule is connected with the

- **A.** Numbering of event in PERT/CPM
- **B.** Creation of parallel activities
- **C.** Queuing theory
- **D.** Elimination of dummy activity

**Answer:** **A** (Numbering of event in PERT/CPM)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0332`*

### 333. Training of the employees increases which of the quality costs?

- **A.** Prevention cost
- **B.** Appraisal cost
- **C.** Internal failure cost
- **D.** External failure cost

**Answer:** **A** (Prevention cost)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0333`*

### 334. Which is the correct representation of third angle projection?

- **A.** Image (a)
- **B.** Image (b)
- **C.** Image (c)
- **D.** Image (d)

**Answer:** **B** (Image (b))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0334`*

### 335. Minimum criteria to work as engineer in Nepal

- **A.** Pass diploma
- **B.** Pass Bachelor in engineering
- **C.** Have engineering license
- **D.** No any requirement

**Answer:** **C** (Have engineering license)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0335`*

### 336. For the same stated annual interest rate, which rate will yield higher returns over time?

- **A.** Nominal Rate
- **B.** Effective Annual Rate (EAR) or Compounded Rate
- **C.** Both are equal
- **D.** Depends on the compounding frequency

**Answer:** **B** (Effective Annual Rate (EAR) or Compounded Rate)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0336`*

### 337. Which of the following is the 3D curve?

- **A.** Helix
- **B.** Clothoid
- **C.** Spiral
- **D.** Circular

**Answer:** **A** (Helix)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0337`*

### 338. Number of share holders for Private limited company is limited to:

- **A.** 1
- **B.** 10
- **C.** 50
- **D.** no limit

**Answer:** **C** (50)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0338`*

### 339. Which of the following is typically EXCLUDED from capital budgeting decisions?

- **A.** Purchase of new machinery for production expansion
- **B.** Investment in current assets like inventory
- **C.** Acquisition of a new factory building
- **D.** Development costs for a new product line

**Answer:** **B** (Investment in current assets like inventory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0339`*

### 340. Exam taken by NEC as per act is

- **A.** minimum 2 times a year
- **B.** minimum 4 times a year
- **C.** minimum 3 times a year
- **D.** minimum 1 times a year

**Answer:** **A** (minimum 2 times a year)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0340`*

### 341. Labour act was effective from:

- **A.** 2048
- **B.** 2050
- **C.** 2046
- **D.** 2052

**Answer:** **A** (2048)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0341`*

### 342. In IRR method revenue is reinvested at

- **A.** same rate
- **B.** not at same rate
- **C.** not invested at all
- **D.** double the rate

**Answer:** **A** (same rate)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH10-0342`*

### 343. What is the purpose of a standard drawing sheet?

- **A.** To provide a consistent format for technical drawings
- **B.** To optimize performance
- **C.** To manage data storage
- **D.** To create artistic designs

**Answer:** **A** (To provide a consistent format for technical drawings)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0343`*

### 344. In engineering drawings, what do dimensions indicate?

- **A.** The size and location of features
- **B.** The color of the object
- **C.** The material properties
- **D.** The historical significance

**Answer:** **A** (The size and location of features)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0344`*

### 345. What is the function of a scale in engineering drawings?

- **A.** To represent real-world sizes in a manageable format
- **B.** To enhance aesthetic appeal
- **C.** To indicate weight limits
- **D.** To demonstrate color variations

**Answer:** **A** (To represent real-world sizes in a manageable format)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0345`*

### 346. What does a line diagram represent?

- **A.** A simplified representation of an object using lines
- **B.** A detailed description of materials
- **C.** The performance metrics of a system
- **D.** A three-dimensional view of an object

**Answer:** **A** (A simplified representation of an object using lines)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0346`*

### 347. Which projection method shows an object as viewed from above?

- **A.** Orthographic projection
- **B.** Isometric projection
- **C.** Pictorial view
- **D.** Sectional drawing

**Answer:** **A** (Orthographic projection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0347`*

### 348. What is an isometric projection?

- **A.** A method to represent three-dimensional objects on a two-dimensional plane
- **B.** A flat representation of an object
- **C.** A technique for illustrating surface details
- **D.** A way to create sectional views

**Answer:** **A** (A method to represent three-dimensional objects on a two-dimensional plane)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0348`*

### 349. In a pictorial view, how are dimensions typically represented?

- **A.** In a way that emphasizes depth and perspective
- **B.** In a two-dimensional format only
- **C.** As lines without any scale
- **D.** With hidden lines only

**Answer:** **A** (In a way that emphasizes depth and perspective)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0349`*

### 350. What does a sectional drawing illustrate?

- **A.** Internal features of an object as if it were cut through
- **B.** The external appearance of an object
- **C.** The weight distribution of a structure
- **D.** The historical evolution of a design

**Answer:** **A** (Internal features of an object as if it were cut through)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0350`*

### 351. What is the standard scale used in engineering drawings?

- **A.** 1:100
- **B.** 1:1
- **C.** 1:10
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0351`*

### 352. What is a common use of orthographic projection?

- **A.** To provide multiple views of an object from different angles
- **B.** To represent texture and color
- **C.** To show only one view of an object
- **D.** To indicate weight and material

**Answer:** **A** (To provide multiple views of an object from different angles)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0352`*

### 353. Which line type is used to represent hidden edges in a drawing?

- **A.** Dashed line
- **B.** Solid line
- **C.** Dotted line
- **D.** Chain line

**Answer:** **A** (Dashed line)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0353`*

### 354. How are dimensions typically shown in isometric drawings?

- **A.** Parallel to the axes
- **B.** Perpendicular to the axes
- **C.** Randomly placed
- **D.** Not included

**Answer:** **A** (Parallel to the axes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0354`*

### 355. In an engineering drawing, what does the term 'tolerance' refer to?

- **A.** The allowable variation in a dimension
- **B.** The color of the object
- **C.** The historical context of the design
- **D.** The aesthetic appeal of the drawing

**Answer:** **A** (The allowable variation in a dimension)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0355`*

### 356. What is the purpose of a title block in an engineering drawing?

- **A.** To provide essential information about the drawing
- **B.** To enhance the visual appeal
- **C.** To illustrate complex concepts
- **D.** To manage user interactions

**Answer:** **A** (To provide essential information about the drawing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0356`*

### 357. Which view is commonly used to represent the top-down view of an object?

- **A.** Plan view
- **B.** Elevation view
- **C.** Section view
- **D.** Isometric view

**Answer:** **A** (Plan view)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0357`*

### 358. What is the main advantage of using sectional views in engineering drawings?

- **A.** They provide clarity about internal features
- **B.** They eliminate the need for external features
- **C.** They enhance aesthetic appeal
- **D.** They simplify color representation

**Answer:** **A** (They provide clarity about internal features)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0358`*

### 359. How is a dimension line typically represented?

- **A.** A solid line with arrowheads at both ends
- **B.** A dashed line
- **C.** A dotted line
- **D.** A wavy line

**Answer:** **A** (A solid line with arrowheads at both ends)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0359`*

### 360. What is the primary purpose of a drawing scale?

- **A.** To accurately represent the size of an object
- **B.** To optimize performance
- **C.** To manage user interactions
- **D.** To document history

**Answer:** **A** (To accurately represent the size of an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0360`*

### 361. In which type of drawing are three-dimensional objects represented in two dimensions using angles of 30 degrees?

- **A.** Isometric drawing
- **B.** Orthographic drawing
- **C.** Pictorial drawing
- **D.** Sectional drawing

**Answer:** **A** (Isometric drawing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0361`*

### 362. Which of the following best describes pictorial views?

- **A.** They provide a realistic representation of objects.
- **B.** They are only used for technical specifications.
- **C.** They represent multiple views of an object.
- **D.** They are used to indicate hidden features.

**Answer:** **A** (They provide a realistic representation of objects.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0362`*

### 363. What is the main purpose of engineering drawing standards?

- **A.** To ensure consistency and clarity in technical communication
- **B.** To optimize performance
- **C.** To eliminate the need for sketches
- **D.** To enhance artistic expression

**Answer:** **A** (To ensure consistency and clarity in technical communication)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0363`*

### 364. What is an elevation view?

- **A.** A view of an object from the front, side, or back
- **B.** A view of an object from above
- **C.** A perspective drawing of an object
- **D.** A sectional view

**Answer:** **A** (A view of an object from the front, side, or back)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0364`*

### 365. In engineering drawings, what does the abbreviation 'DWG' stand for?

- **A.** Drawing
- **B.** Design Weight
- **C.** Drafting Workgroup
- **D.** Designated Width Gauge

**Answer:** **A** (Drawing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0365`*

### 366. Why is it important to label parts and features in a drawing?

- **A.** To provide clear identification and reference
- **B.** To enhance the artistic quality
- **C.** To optimize performance
- **D.** To simplify the drawing process

**Answer:** **A** (To provide clear identification and reference)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0366`*

### 367. What does a cutting plane line indicate in a sectional view?

- **A.** The location of the section cut
- **B.** The weight of the material
- **C.** The color of the object
- **D.** The date of the drawing

**Answer:** **A** (The location of the section cut)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0367`*

### 368. How is a leader line used in engineering drawings?

- **A.** To connect a note to a feature
- **B.** To indicate hidden lines
- **C.** To define dimensions
- **D.** To represent scale

**Answer:** **A** (To connect a note to a feature)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0368`*

### 369. In an orthographic projection, how many principal views are typically used?

- **A.** 3
- **B.** 2
- **C.** 1
- **D.** 4

**Answer:** **A** (3)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0369`*

### 370. The ratio of height to length of an arrow in dimensioning is ___

- **A.** 1:2
- **B.** 1:3
- **C.** 1:4
- **D.** 1:1.5

**Answer:** **B** (1:3)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0370`*

### 371. Dimensioning doesn’t represent _____

- **A.** height
- **B.** length
- **C.** depth
- **D.** material

**Answer:** **D** (material)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0371`*

### 372. Which is the wrong statement regarding dimensions?

- **A.** Every dimension must be given, but none should be given more than once
- **B.** Every dimension should be written to the left side of the drawing
- **C.** Dimensions should be placed outside the views
- **D.** A centre line should not be used as a dimension line

**Answer:** **B** (Every dimension should be written to the left side of the drawing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0372`*

### 373. Dimension lines should be drawn at least ________mm away from the outlines and from each other.

- **A.** 5
- **B.** 6
- **C.** 7
- **D.** 8

**Answer:** **D** (8)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0373`*

### 374. Two types of dimensions needed on a drawing are: i) size or functional dimensions and ii) location or datum dimensions.

- **A.** True
- **B.** False

**Answer:** **A** (True)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0374`*

### 375. An outline or a centre line should be used as a dimension line.

- **A.** True
- **B.** False

**Answer:** **B** (False)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0375`*

### 376. Which is the wrong statement from the below options?

- **A.** As far as possible all dimensions should be given in millimeters, omitting the abbreviation mm
- **B.** The height of the dimension figures should be from 3mm to 5mm
- **C.** A zero must always precede the decimal point when the dimension is less than unity
- **D.** The dimensions should only be given in mm

**Answer:** **D** (The dimensions should only be given in mm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0376`*

### 377. Location and datum dimensions indicate __________

- **A.** length
- **B.** diameter
- **C.** height
- **D.** position

**Answer:** **D** (position)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0377`*

### 378. Size or functional dimensions do not indicate _________________

- **A.** thickness
- **B.** radius
- **C.** depth
- **D.** position

**Answer:** **D** (position)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0378`*

### 379. What is the purpose of dimensioning in engineering drawings?

- **A.** To specify the materials used
- **B.** To provide information on the design
- **C.** To indicate the size and shape of the object
- **D.** To represent the color of the object

**Answer:** **C** (To indicate the size and shape of the object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0379`*

### 380. Which type of dimension indicates the distance between two features?

- **A.** Size dimension
- **B.** Location dimension
- **C.** Reference dimension
- **D.** Angular dimension

**Answer:** **B** (Location dimension)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0380`*

### 381. In dimensioning, what is the standard unit of measurement typically used?

- **A.** Inches
- **B.** Millimeters
- **C.** Feet
- **D.** Centimeters

**Answer:** **B** (Millimeters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0381`*

### 382. What type of line is used to represent the dimension of an object?

- **A.** Solid line
- **B.** Dashed line
- **C.** Dimension line
- **D.** Center line

**Answer:** **C** (Dimension line)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0382`*

### 383. What should be the minimum distance between dimension lines?

- **A.** 2 mm
- **B.** 5 mm
- **C.** 10 mm
- **D.** 15 mm

**Answer:** **B** (5 mm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0383`*

### 384. Which type of dimension is used to describe the angle between two lines?

- **A.** Linear dimension
- **B.** Angular dimension
- **C.** Radial dimension
- **D.** Diameter dimension

**Answer:** **B** (Angular dimension)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0384`*

### 385. When should you use a leader line in a drawing?

- **A.** To indicate dimension values
- **B.** To connect a note to a specific feature
- **C.** To show hidden lines
- **D.** To represent center lines

**Answer:** **B** (To connect a note to a specific feature)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0385`*

### 386. Which of the following is a correct statement about dimensioning?

- **A.** Dimensions can be placed inside the view if space permits
- **B.** All dimensions must be shown with a uniform height
- **C.** Dimensioning should be done only on one view
- **D.** Dimensions should not overlap with other lines

**Answer:** **D** (Dimensions should not overlap with other lines)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0386`*

### 387. What is the purpose of using reference dimensions?

- **A.** To provide exact measurements
- **B.** To help with the fabrication process
- **C.** To indicate non-critical dimensions
- **D.** To replace other dimensions

**Answer:** **C** (To indicate non-critical dimensions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0387`*

### 388. Which dimensioning method shows the size and location of a feature in one dimension?

- **A.** Baseline dimensioning
- **B.** Chain dimensioning
- **C.** Angular dimensioning
- **D.** Ordinate dimensioning

**Answer:** **B** (Chain dimensioning)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0388`*

### 389. What are the dimensions of A3 and A4 paper?

- **A.** A3: 297mm x 420mm, A4: 210mm x 297mm
- **B.** A3: 210mm x 297mm, A4: 297mm x 420mm
- **C.** A3: 420mm x 594mm, A4: 297mm x 420mm
- **D.** A3: 297mm x 594mm, A4: 210mm x 420mm

**Answer:** **A** (A3: 297mm x 420mm, A4: 210mm x 297mm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0389`*

### 390. What is cash flow in project management?

- **A.** The total cash that flows in and out of a project over a specific period
- **B.** The total revenue generated from the project
- **C.** The expenses incurred during the project
- **D.** The profits earned after project completion

**Answer:** **A** (The total cash that flows in and out of a project over a specific period)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0390`*

### 391. Why is the time value of money important in engineering economics?

- **A.** It allows for accurate cost estimations
- **B.** It ensures proper cash flow management
- **C.** It reflects the opportunity cost of capital
- **D.** It simplifies project budgeting

**Answer:** **C** (It reflects the opportunity cost of capital)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0391`*

### 392. What does NPV stand for?

- **A.** Net Present Value
- **B.** Net Profit Value
- **C.** New Present Value
- **D.** Net Profit Variance

**Answer:** **A** (Net Present Value)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0392`*

### 393. What is the main purpose of conducting an IRR analysis?

- **A.** To estimate project costs
- **B.** To evaluate the profitability of potential investments
- **C.** To assess market risks
- **D.** To calculate depreciation

**Answer:** **B** (To evaluate the profitability of potential investments)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0393`*

### 394. What does MARR stand for?

- **A.** Minimum Acceptable Rate of Return
- **B.** Maximum Allowable Rate of Return
- **C.** Mean Average Rate of Return
- **D.** Minimum Average Rate of Return

**Answer:** **A** (Minimum Acceptable Rate of Return)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0394`*

### 395. What is the Discounted Payback Period?

- **A.** The time it takes for cash inflows to repay the initial investment
- **B.** The time it takes for discounted cash flows to equal the initial investment
- **C.** The total profit generated by a project
- **D.** The time until project completion

**Answer:** **B** (The time it takes for discounted cash flows to equal the initial investment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0395`*

### 396. What is depreciation in engineering economics?

- **A.** The reduction in the value of an asset over time
- **B.** The total revenue generated from an asset
- **C.** The maintenance cost of an asset
- **D.** The increase in asset value over time

**Answer:** **A** (The reduction in the value of an asset over time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0396`*

### 397. How does taxation affect project cash flows?

- **A.** It reduces the net cash inflow
- **B.** It increases project costs
- **C.** It has no effect on cash flows
- **D.** It improves project profitability

**Answer:** **A** (It reduces the net cash inflow)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0397`*

### 398. What is the primary purpose of cost estimation?

- **A.** To determine the quality of the project
- **B.** To assess the economic feasibility of the project
- **C.** To calculate project risks
- **D.** To finalize project timelines

**Answer:** **B** (To assess the economic feasibility of the project)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0398`*

### 399. What is a cash flow statement?

- **A.** A summary of cash inflows and outflows over a period
- **B.** A report of total project expenses
- **C.** A breakdown of profits generated by the project
- **D.** A financial forecast for future projects

**Answer:** **A** (A summary of cash inflows and outflows over a period)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0399`*

### 400. What is the significance of comparing alternatives in engineering economics?

- **A.** To identify the most cost-effective option
- **B.** To ensure compliance with regulations
- **C.** To estimate project timelines
- **D.** To evaluate environmental impacts

**Answer:** **A** (To identify the most cost-effective option)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0400`*

### 401. Why is it important to understand discount rates?

- **A.** It affects the project's overall costs
- **B.** It determines the present value of future cash flows
- **C.** It has no significant impact
- **D.** It increases project duration

**Answer:** **B** (It determines the present value of future cash flows)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0401`*

### 402. How is the Internal Rate of Return (IRR) calculated?

- **A.** By finding the discount rate that makes NPV zero
- **B.** By averaging the project's cash flows
- **C.** By estimating total project costs
- **D.** By calculating depreciation

**Answer:** **A** (By finding the discount rate that makes NPV zero)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0402`*

### 403. What does the term 'salvage value' refer to?

- **A.** The initial cost of an asset
- **B.** The estimated value of an asset at the end of its useful life
- **C.** The cost of repairs
- **D.** The total revenue from an asset

**Answer:** **B** (The estimated value of an asset at the end of its useful life)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0403`*

### 404. What is the main purpose of a feasibility study?

- **A.** To estimate project costs
- **B.** To assess the potential for success of a project
- **C.** To calculate cash flows
- **D.** To determine project timelines

**Answer:** **B** (To assess the potential for success of a project)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0404`*

### 405. What is the formula for calculating NPV?

- **A.** NPV = ∑(Cash inflow / (1 + r)^t) - Initial Investment
- **B.** NPV = Cash inflow - Initial Investment
- **C.** NPV = ∑(Cash outflow / (1 + r)^t) + Initial Investment
- **D.** NPV = ∑(Cash inflow * (1 + r)^t) - Initial Investment

**Answer:** **A** (NPV = ∑(Cash inflow / (1 + r)^t) - Initial Investment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0405`*

### 406. What is the importance of understanding the economic life of an asset?

- **A.** It affects the decision to replace the asset
- **B.** It determines project costs
- **C.** It has no impact on cash flows
- **D.** It is only relevant for budgeting

**Answer:** **A** (It affects the decision to replace the asset)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0406`*

### 407. How is the Payback Period calculated?

- **A.** Total initial investment / Annual cash inflow
- **B.** Total cash inflow / Total cash outflow
- **C.** Total cash inflow / Annual revenue
- **D.** Total annual revenue / Total expenses

**Answer:** **A** (Total initial investment / Annual cash inflow)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0407`*

### 408. What is the role of the discount rate in investment analysis?

- **A.** To measure project duration
- **B.** To reflect the risk associated with the investment
- **C.** To determine cash flow timing
- **D.** To estimate tax liabilities

**Answer:** **B** (To reflect the risk associated with the investment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0408`*

### 409. What does it mean if a project has a negative NPV?

- **A.** The project is expected to generate profits
- **B.** The project is expected to incur losses
- **C.** The project has an uncertain outcome
- **D.** The project is not viable

**Answer:** **B** (The project is expected to incur losses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0409`*

### 410. What is the main factor that affects the time value of money?

- **A.** Inflation
- **B.** Project duration
- **C.** Depreciation
- **D.** Cash flow timing

**Answer:** **A** (Inflation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0410`*

### 411. In the context of engineering economics, what is 'break-even analysis'?

- **A.** A method to determine project profitability
- **B.** A technique to calculate total costs
- **C.** An analysis of market trends
- **D.** A way to measure cash flow timing

**Answer:** **A** (A method to determine project profitability)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0411`*

### 412. How can an engineering manager use IRR in decision-making?

- **A.** To measure project duration
- **B.** To compare the profitability of multiple projects
- **C.** To estimate project costs
- **D.** To evaluate market risks

**Answer:** **B** (To compare the profitability of multiple projects)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0412`*

### 413. What is the effect of depreciation on taxable income?

- **A.** It increases taxable income
- **B.** It decreases taxable income
- **C.** It has no effect
- **D.** It is only relevant for financial reporting

**Answer:** **B** (It decreases taxable income)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0413`*

### 414. What is the main purpose of using financial ratios in engineering economics?

- **A.** To measure project performance
- **B.** To estimate project costs
- **C.** To evaluate employee performance
- **D.** To determine market risks

**Answer:** **A** (To measure project performance)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0414`*

### 415. Calculate the NPV if the initial investment is $10,000, and cash inflows for the next 5 years are $3,000 each year, with a discount rate of 10%.

- **A.** $1,235.57
- **B.** $2,000.00
- **C.** $3,500.00
- **D.** $5,000.00

**Answer:** **A** ($1,235.57)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0415`*

### 416. A project requires an initial investment of $50,000 and generates cash inflows of $15,000 annually. What is the Payback Period?

- **A.** 2.5 years
- **B.** 3.33 years
- **C.** 4 years
- **D.** 5 years

**Answer:** **B** (3.33 years)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0416`*

### 417. If the IRR of a project is 12% and the MARR is 10%, should the project be accepted?

- **A.** Yes
- **B.** No
- **C.** Maybe
- **D.** It depends on other factors

**Answer:** **A** (Yes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0417`*

### 418. A company expects to sell an asset for $20,000 after 10 years. What is the present value of the salvage value at a discount rate of 5%?

- **A.** $12,207.63
- **B.** $15,000.00
- **C.** $10,000.00
- **D.** $8,000.00

**Answer:** **A** ($12,207.63)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0418`*

### 419. Calculate the total cash inflow over 5 years if the annual inflow is $7,000.

- **A.** $28,000
- **B.** $35,000
- **C.** $42,000
- **D.** $45,000

**Answer:** **B** ($35,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0419`*

### 420. What is the future value of an investment of $5,000 after 5 years at an interest rate of 6% per annum?

- **A.** $6,744.00
- **B.** $7,500.00
- **C.** $8,000.00
- **D.** $9,000.00

**Answer:** **A** ($6,744.00)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0420`*

### 421. A project has an NPV of $2,500, an initial investment of $15,000, and cash inflows of $5,000 annually. What is the IRR?

- **A.** 8%
- **B.** 10%
- **C.** 12%
- **D.** 15%

**Answer:** **B** (10%)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0421`*

### 422. If the MARR is 8% and a project generates cash inflows of $4,000 for 6 years, with an initial investment of $10,000, what is the NPV?

- **A.** $2,000
- **B.** $3,500
- **C.** $4,000
- **D.** $1,500

**Answer:** **A** ($2,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0422`*

### 423. A company purchased machinery for $30,000 with a useful life of 10 years and a salvage value of $5,000. What is the annual depreciation using the straight-line method?

- **A.** $2,500
- **B.** $3,000
- **C.** $2,000
- **D.** $4,000

**Answer:** **A** ($2,500)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0423`*

### 424. A project has a cash inflow of $10,000 per year for 4 years. If the discount rate is 7%, what is the present value of these cash inflows?

- **A.** $30,000
- **B.** $27,100
- **C.** $28,000
- **D.** $25,000

**Answer:** **B** ($27,100)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0424`*

### 425. If a project requires an initial investment of $100,000 and generates cash inflows of $30,000 for the first three years, what is the cumulative cash flow at the end of year 3?

- **A.** $90,000
- **B.** $60,000
- **C.** $30,000
- **D.** $100,000

**Answer:** **A** ($90,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0425`*

### 426. A project is expected to generate cash flows of $5,000, $10,000, and $15,000 over three years. If the discount rate is 5%, what is the NPV?

- **A.** $27,520.89
- **B.** $28,571.43
- **C.** $30,000.00
- **D.** $25,000.00

**Answer:** **A** ($27,520.89)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0426`*

### 427. If the initial investment is $20,000 and cash inflows are expected to be $8,000 annually for 5 years, what is the Payback Period?

- **A.** 2.5 years
- **B.** 3 years
- **C.** 2 years
- **D.** 5 years

**Answer:** **A** (2.5 years)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0427`*

### 428. What is the formula for calculating the Payback Period?

- **A.** Payback Period = Initial Investment / Annual Cash Inflow
- **B.** Payback Period = Annual Cash Inflow / Initial Investment
- **C.** Payback Period = Total Cash Inflows / Total Cash Outflows
- **D.** Payback Period = Total Revenue / Total Costs

**Answer:** **A** (Payback Period = Initial Investment / Annual Cash Inflow)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0428`*

### 429. What is the formula for calculating the Internal Rate of Return (IRR)?

- **A.** NPV = 0
- **B.** IRR = Cash inflow / Cash outflow
- **C.** IRR = (Cash inflow - Cash outflow) / Cash outflow
- **D.** IRR = (1 + r)^t

**Answer:** **A** (NPV = 0)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0429`*

### 430. What is the formula for calculating the future value of an investment?

- **A.** FV = PV × (1 + r)^t
- **B.** FV = PV / (1 + r)^t
- **C.** FV = PV × (1 - r)^t
- **D.** FV = PV + (r × t)

**Answer:** **A** (FV = PV × (1 + r)^t)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0430`*

### 431. How is the Present Value (PV) calculated?

- **A.** PV = FV / (1 + r)^t
- **B.** PV = FV × (1 + r)^t
- **C.** PV = FV - (r × t)
- **D.** PV = FV + (r × t)

**Answer:** **A** (PV = FV / (1 + r)^t)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0431`*

### 432. What is the formula for calculating depreciation using the straight-line method?

- **A.** Depreciation = (Cost - Salvage Value) / Useful Life
- **B.** Depreciation = Cost × (1 - Salvage Value)
- **C.** Depreciation = Cost / Useful Life
- **D.** Depreciation = Salvage Value / Useful Life

**Answer:** **A** (Depreciation = (Cost - Salvage Value) / Useful Life)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0432`*

### 433. What is the formula for calculating the required rate of return?

- **A.** Required Rate of Return = Risk-Free Rate + Risk Premium
- **B.** Required Rate of Return = Dividend / Current Price
- **C.** Required Rate of Return = (Dividend + Capital Gain) / Initial Investment
- **D.** Required Rate of Return = Initial Investment / Total Cash Flows

**Answer:** **A** (Required Rate of Return = Risk-Free Rate + Risk Premium)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0433`*

### 434. How is the equivalent annual cost (EAC) calculated?

- **A.** EAC = NPV / Present Value Factor
- **B.** EAC = NPV × (r / (1 - (1 + r)^-n))
- **C.** EAC = NPV + Annual Costs
- **D.** EAC = Total Costs / Useful Life

**Answer:** **B** (EAC = NPV × (r / (1 - (1 + r)^-n)))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0434`*

### 435. What is the formula for calculating the effective annual rate (EAR)?

- **A.** EAR = (1 + r/n)^(n*t) - 1
- **B.** EAR = r × t
- **C.** EAR = r / (1 - (1 + r)^-n)
- **D.** EAR = r + (1 + r)^t

**Answer:** **A** (EAR = (1 + r/n)^(n*t) - 1)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0435`*

### 436. What is the formula for calculating the marginal tax rate?

- **A.** Marginal Tax Rate = (Tax Payable / Taxable Income) × 100
- **B.** Marginal Tax Rate = Change in Tax / Change in Income
- **C.** Marginal Tax Rate = Total Tax / Total Income
- **D.** Marginal Tax Rate = Tax Rate × Taxable Income

**Answer:** **B** (Marginal Tax Rate = Change in Tax / Change in Income)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0436`*

### 437. How is the Discounted Payback Period calculated?

- **A.** Discounted Payback Period = Initial Investment / Annual Cash Inflow
- **B.** Discounted Payback Period = Total Cash Inflows / Discount Rate
- **C.** Discounted Payback Period = Time taken to recover investment in discounted cash flows
- **D.** Discounted Payback Period = NPV / Cash Inflows

**Answer:** **C** (Discounted Payback Period = Time taken to recover investment in discounted cash flows)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0437`*

### 438. What is the formula for calculating the total project cost?

- **A.** Total Project Cost = Direct Costs + Indirect Costs + Contingencies
- **B.** Total Project Cost = Direct Costs × (1 + Indirect Costs)
- **C.** Total Project Cost = Total Revenue - Total Costs
- **D.** Total Project Cost = Initial Investment + Operating Costs

**Answer:** **A** (Total Project Cost = Direct Costs + Indirect Costs + Contingencies)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0438`*

### 439. What is the formula for calculating return on investment (ROI)?

- **A.** ROI = (Net Profit / Cost of Investment) × 100
- **B.** ROI = (Gross Profit / Total Revenue) × 100
- **C.** ROI = (Total Revenue - Total Costs) / Total Costs
- **D.** ROI = (Net Profit - Taxes) / Total Assets

**Answer:** **A** (ROI = (Net Profit / Cost of Investment) × 100)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0439`*

### 440. What is the formula for calculating the effective interest rate?

- **A.** Effective Interest Rate = Nominal Rate / (1 - (1 + r)^-n)
- **B.** Effective Interest Rate = (1 + r/n)^(n*t) - 1
- **C.** Effective Interest Rate = (Total Interest / Principal) × 100
- **D.** Effective Interest Rate = (Total Payments / Loan Amount) × 100

**Answer:** **B** (Effective Interest Rate = (1 + r/n)^(n*t) - 1)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0440`*

### 441. What is the formula for calculating the simple interest?

- **A.** Simple Interest = Principal × Rate × Time
- **B.** Simple Interest = Principal / (1 + Rate)^Time
- **C.** Simple Interest = Principal × (1 + Rate)^Time
- **D.** Simple Interest = (Principal - Total Amount) / Time

**Answer:** **A** (Simple Interest = Principal × Rate × Time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0441`*

### 442. How is the depreciation expense calculated under the declining balance method?

- **A.** Depreciation Expense = Book Value × Depreciation Rate
- **B.** Depreciation Expense = (Cost - Salvage Value) / Useful Life
- **C.** Depreciation Expense = Total Cost / Useful Life
- **D.** Depreciation Expense = Salvage Value × (1 - Rate)

**Answer:** **A** (Depreciation Expense = Book Value × Depreciation Rate)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0442`*

### 443. What are the main classifications of projects?

- **A.** Operational and Strategic
- **B.** Short-term and Long-term
- **C.** Public and Private
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0443`*

### 444. What is the first phase of the project life cycle?

- **A.** Execution
- **B.** Closure
- **C.** Planning
- **D.** Initiation

**Answer:** **D** (Initiation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0444`*

### 445. What is the primary objective of project planning?

- **A.** Define project scope
- **B.** Allocate resources
- **C.** Set timelines
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0445`*

### 446. Which scheduling technique uses a bar chart for visualization?

- **A.** Gantt Chart
- **B.** PERT
- **C.** CPM
- **D.** Fishbone Diagram

**Answer:** **A** (Gantt Chart)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0446`*

### 447. What does CPM stand for in project scheduling?

- **A.** Critical Path Method
- **B.** Cost Performance Measurement
- **C.** Control Project Management
- **D.** Continuous Process Management

**Answer:** **A** (Critical Path Method)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0447`*

### 448. In PERT analysis, what does the acronym stand for?

- **A.** Project Evaluation and Review Technique
- **B.** Program Evaluation and Review Technique
- **C.** Performance Evaluation and Review Technique
- **D.** Project Execution and Review Technique

**Answer:** **A** (Project Evaluation and Review Technique)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0448`*

### 449. What is resource leveling?

- **A.** Adjusting project timelines to optimize resource use
- **B.** Allocating more resources to critical tasks
- **C.** Rescheduling non-critical tasks to free up resources
- **D.** Increasing project budget for resources

**Answer:** **A** (Adjusting project timelines to optimize resource use)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0449`*

### 450. What is resource smoothing?

- **A.** Delaying tasks to avoid resource conflicts
- **B.** Adjusting task durations to minimize fluctuations in resource use
- **C.** Increasing resources to meet project deadlines
- **D.** Using fewer resources to cut costs

**Answer:** **B** (Adjusting task durations to minimize fluctuations in resource use)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0450`*

### 451. What is the purpose of monitoring and controlling in project management?

- **A.** To ensure project stays on track
- **B.** To identify risks early
- **C.** To make adjustments as needed
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0451`*

### 452. What is a key benefit of using a Gantt chart?

- **A.** Easy visualization of task timelines
- **B.** Allows for detailed task breakdown
- **C.** Provides a method for cost estimation
- **D.** None of the above

**Answer:** **A** (Easy visualization of task timelines)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0452`*

### 453. What does the critical path in a project schedule represent?

- **A.** The sequence of tasks that determines the minimum project duration
- **B.** Tasks that have slack time
- **C.** Tasks that can be completed concurrently
- **D.** Tasks that are least important

**Answer:** **A** (The sequence of tasks that determines the minimum project duration)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0453`*

### 454. In project management, what does a milestone represent?

- **A.** A significant point in the project timeline
- **B.** A cost associated with the project
- **C.** A specific resource allocation
- **D.** An optional task

**Answer:** **A** (A significant point in the project timeline)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0454`*

### 455. What is the purpose of a project charter?

- **A.** To define the project scope
- **B.** To secure project funding
- **C.** To outline project objectives and stakeholders
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0455`*

### 456. What is a common tool used for project scheduling?

- **A.** PERT Chart
- **B.** Fishbone Diagram
- **C.** SWOT Analysis
- **D.** RACI Matrix

**Answer:** **A** (PERT Chart)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0456`*

### 457. What is an example of a project constraint?

- **A.** Scope
- **B.** Time
- **C.** Cost
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0457`*

### 458. What does the acronym WBS stand for?

- **A.** Work Breakdown Structure
- **B.** Work Budget System
- **C.** Workflow Balance Sheet
- **D.** Work-Based Scheduling

**Answer:** **A** (Work Breakdown Structure)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0458`*

### 459. Which of the following is a qualitative risk analysis technique?

- **A.** Monte Carlo Simulation
- **B.** SWOT Analysis
- **C.** Cost-Benefit Analysis
- **D.** Earned Value Management

**Answer:** **B** (SWOT Analysis)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0459`*

### 460. What is the significance of a baseline in project management?

- **A.** It serves as a standard for measuring performance
- **B.** It defines project scope
- **C.** It outlines stakeholder responsibilities
- **D.** It is the final project report

**Answer:** **A** (It serves as a standard for measuring performance)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0460`*

### 461. What is a common method for evaluating project performance?

- **A.** Earned Value Management
- **B.** SWOT Analysis
- **C.** Stakeholder Analysis
- **D.** Cost-Benefit Analysis

**Answer:** **A** (Earned Value Management)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0461`*

### 462. What is a risk mitigation strategy?

- **A.** Avoiding the risk
- **B.** Transferring the risk
- **C.** Accepting the risk
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0462`*

### 463. Which of the following best describes the concept of stakeholder management?

- **A.** Engaging and managing project stakeholders to ensure their needs are met
- **B.** Focusing solely on the project team
- **C.** Ensuring project funding is secure
- **D.** None of the above

**Answer:** **A** (Engaging and managing project stakeholders to ensure their needs are met)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0463`*

### 464. What does 'scope creep' refer to in project management?

- **A.** Uncontrolled changes or continuous growth in a project's scope
- **B.** A planned expansion of project scope
- **C.** A reduction in project resources
- **D.** None of the above

**Answer:** **A** (Uncontrolled changes or continuous growth in a project's scope)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0464`*

### 465. What is the role of a project manager?

- **A.** To oversee the entire project from initiation to closure
- **B.** To handle only technical aspects of the project
- **C.** To be responsible solely for budget management
- **D.** To manage the project team exclusively

**Answer:** **A** (To oversee the entire project from initiation to closure)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0465`*

### 466. In project scheduling, what does a float or slack time represent?

- **A.** The total time a task can be delayed without affecting the project
- **B.** The time taken to complete a task
- **C.** The time between project milestones
- **D.** None of the above

**Answer:** **A** (The total time a task can be delayed without affecting the project)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0466`*

### 467. A project has three tasks: Task A (5 days), Task B (10 days), and Task C (15 days). What is the total project duration assuming no overlapping?

- **A.** 20 days
- **B.** 30 days
- **C.** 25 days
- **D.** 35 days

**Answer:** **B** (30 days)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0467`*

### 468. If a project has a budget of $50,000 and is 60% complete, how much of the budget has been spent?

- **A.** $20,000
- **B.** $30,000
- **C.** $40,000
- **D.** $50,000

**Answer:** **B** ($30,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0468`*

### 469. A project has a critical path duration of 20 days. If one task on the critical path takes 3 days longer than planned, what is the new project duration?

- **A.** 22 days
- **B.** 25 days
- **C.** 23 days
- **D.** 20 days

**Answer:** **C** (23 days)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0469`*

### 470. If a project has 5 tasks and each task takes 2 days, what is the total duration if tasks can be completed in parallel?

- **A.** 2 days
- **B.** 5 days
- **C.** 10 days
- **D.** 8 days

**Answer:** **A** (2 days)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0470`*

### 471. A project requires 4 resources for 10 days. If each resource costs $200 per day, what is the total cost?

- **A.** $6,000
- **B.** $8,000
- **C.** $10,000
- **D.** $4,000

**Answer:** **B** ($8,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0471`*

### 472. If a project has a total of 100 hours of work and 5 team members, what is the expected work hours per member?

- **A.** 10 hours
- **B.** 20 hours
- **C.** 25 hours
- **D.** 15 hours

**Answer:** **B** (20 hours)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0472`*

### 473. If a project task has a duration of 7 days and is 4 days behind schedule, how many days are left to complete it?

- **A.** 2 days
- **B.** 3 days
- **C.** 4 days
- **D.** 5 days

**Answer:** **B** (3 days)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0473`*

### 474. A project has a total budget of $120,000. If the project is 75% complete, what is the remaining budget?

- **A.** $20,000
- **B.** $30,000
- **C.** $40,000
- **D.** $50,000

**Answer:** **B** ($30,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0474`*

### 475. If a project has 8 milestones and each milestone is achieved every 3 weeks, how long will it take to achieve all milestones?

- **A.** 24 weeks
- **B.** 20 weeks
- **C.** 18 weeks
- **D.** 16 weeks

**Answer:** **A** (24 weeks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0475`*

### 476. A project has a total of 40 tasks. If 25 tasks are completed, what percentage of tasks is done?

- **A.** 50%
- **B.** 62.5%
- **C.** 75%
- **D.** 80%

**Answer:** **B** (62.5%)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0476`*

### 477. What is the primary purpose of a project management information system (PMIS)?

- **A.** To track project expenses
- **B.** To facilitate project communication
- **C.** To collect and analyze project data
- **D.** To assign project tasks

**Answer:** **C** (To collect and analyze project data)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0477`*

### 478. What is a key component of project risk management?

- **A.** Risk avoidance
- **B.** Risk sharing
- **C.** Risk acceptance
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0478`*

### 479. What is the main goal of project financing?

- **A.** To allocate resources efficiently
- **B.** To secure funding for project activities
- **C.** To analyze project risks
- **D.** To manage project contracts

**Answer:** **B** (To secure funding for project activities)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0479`*

### 480. Which of the following is typically NOT part of the tendering process?

- **A.** Pre-qualification of bidders
- **B.** Submission of bids
- **C.** Contract negotiation
- **D.** Project execution

**Answer:** **D** (Project execution)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0480`*

### 481. What is the purpose of a contract in project management?

- **A.** To outline project scope
- **B.** To establish terms and conditions between parties
- **C.** To ensure stakeholder engagement
- **D.** To monitor project progress

**Answer:** **B** (To establish terms and conditions between parties)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0481`*

### 482. Which risk management strategy involves transferring the risk to another party?

- **A.** Risk acceptance
- **B.** Risk mitigation
- **C.** Risk avoidance
- **D.** Risk transfer

**Answer:** **D** (Risk transfer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0482`*

### 483. In project financing, what is 'leverage'?

- **A.** The ratio of debt to equity in funding
- **B.** The amount of capital invested
- **C.** The total project cost
- **D.** The duration of the project

**Answer:** **A** (The ratio of debt to equity in funding)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0483`*

### 484. What document is commonly used to invite bidders in a tendering process?

- **A.** Request for Proposal (RFP)
- **B.** Statement of Work (SOW)
- **C.** Project Charter
- **D.** Purchase Order

**Answer:** **A** (Request for Proposal (RFP))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0484`*

### 485. What is a major risk in project management?

- **A.** Scope creep
- **B.** Poor communication
- **C.** Inadequate resources
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0485`*

### 486. Which financing method is characterized by investors receiving a share of profits?

- **A.** Equity financing
- **B.** Debt financing
- **C.** Grants
- **D.** Sponsorships

**Answer:** **A** (Equity financing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0486`*

### 487. What is the primary focus of contract management?

- **A.** Ensuring compliance with terms and conditions
- **B.** Managing project timelines
- **C.** Overseeing project resources
- **D.** Establishing project goals

**Answer:** **A** (Ensuring compliance with terms and conditions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0487`*

### 488. In project risk analysis, what is the purpose of a risk matrix?

- **A.** To visualize project timelines
- **B.** To prioritize risks based on impact and likelihood
- **C.** To allocate resources effectively
- **D.** To track project expenses

**Answer:** **B** (To prioritize risks based on impact and likelihood)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0488`*

### 489. What is the 'golden triangle' in project management?

- **A.** Scope, Time, Cost
- **B.** Quality, Risk, Communication
- **C.** Resources, Stakeholders, Objectives
- **D.** Budget, Schedule, Requirements

**Answer:** **A** (Scope, Time, Cost)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0489`*

### 490. Which of the following best defines 'scope creep'?

- **A.** Unplanned changes in project scope
- **B.** A systematic project review process
- **C.** A method for stakeholder analysis
- **D.** A budget management technique

**Answer:** **A** (Unplanned changes in project scope)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0490`*

### 491. In the context of project financing, what does ROI stand for?

- **A.** Return on Investment
- **B.** Rate of Interest
- **C.** Resource Optimization Index
- **D.** Return on Income

**Answer:** **A** (Return on Investment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0491`*

### 492. What is the primary role of the project sponsor?

- **A.** To manage day-to-day project operations
- **B.** To provide resources and support for the project
- **C.** To conduct project evaluations
- **D.** To oversee contract management

**Answer:** **B** (To provide resources and support for the project)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0492`*

### 493. Which term refers to the total cost incurred to complete a project?

- **A.** Project Budget
- **B.** Project Estimate
- **C.** Project Cost Baseline
- **D.** Project Expenditure

**Answer:** **C** (Project Cost Baseline)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0493`*

### 494. If a project has a budget of $200,000 and is 40% complete, how much has been spent?

- **A.** $60,000
- **B.** $80,000
- **C.** $100,000
- **D.** $120,000

**Answer:** **B** ($80,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0494`*

### 495. A project is expected to last 12 months and is scheduled to incur costs of $600,000. What is the average monthly budget?

- **A.** $45,000
- **B.** $50,000
- **C.** $55,000
- **D.** $60,000

**Answer:** **B** ($50,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0495`*

### 496. If a project has 5 tasks with the following durations: Task 1 (10 days), Task 2 (15 days), Task 3 (7 days), Task 4 (12 days), Task 5 (9 days). What is the total project duration assuming no overlap?

- **A.** 50 days
- **B.** 53 days
- **C.** 55 days
- **D.** 57 days

**Answer:** **B** (53 days)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0496`*

### 497. A contractor bids $150,000 for a project. If the project is expected to take 5 months, what is the monthly cost?

- **A.** $25,000
- **B.** $30,000
- **C.** $35,000
- **D.** $40,000

**Answer:** **B** ($30,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0497`*

### 498. If a project has a total of 25 risks identified and 5 are categorized as high risk, what percentage of risks are high risk?

- **A.** 15%
- **B.** 20%
- **C.** 25%
- **D.** 30%

**Answer:** **B** (20%)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0498`*

### 499. A project's total duration is 40 days, with 5 milestones. How many days are expected between each milestone?

- **A.** 6 days
- **B.** 7 days
- **C.** 8 days
- **D.** 9 days

**Answer:** **C** (8 days)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0499`*

### 500. If a project budget is $120,000 and has 4 phases, what is the average budget per phase?

- **A.** $20,000
- **B.** $25,000
- **C.** $30,000
- **D.** $35,000

**Answer:** **C** ($30,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0500`*

### 501. A contractor needs to submit a bid within 2 weeks. If they spend 3 days gathering information and 4 days preparing the bid, how many days are left for review before submission?

- **A.** 5 days
- **B.** 6 days
- **C.** 7 days
- **D.** 8 days

**Answer:** **C** (7 days)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0501`*

### 502. A project has a cost variance of -$15,000. If the planned value was $100,000, what is the actual cost?

- **A.** $85,000
- **B.** $90,000
- **C.** $95,000
- **D.** $100,000

**Answer:** **A** ($85,000)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0502`*

### 503. If a project requires 300 labor hours and there are 5 team members, how many hours does each member need to contribute on average?

- **A.** 50 hours
- **B.** 55 hours
- **C.** 60 hours
- **D.** 65 hours

**Answer:** **C** (60 hours)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0503`*

### 504. What is the primary focus of engineering ethics?

- **A.** Technical skills
- **B.** Professional responsibility and moral obligations
- **C.** Financial gain
- **D.** Project management

**Answer:** **B** (Professional responsibility and moral obligations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0504`*

### 505. Which of the following is a key principle of sustainable engineering?

- **A.** Minimizing costs at all levels
- **B.** Reducing environmental impact
- **C.** Maximizing production
- **D.** Increasing workforce

**Answer:** **B** (Reducing environmental impact)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0505`*

### 506. What is the purpose of regulatory frameworks in engineering?

- **A.** To limit competition
- **B.** To ensure safety, quality, and compliance
- **C.** To increase profits
- **D.** To reduce labor costs

**Answer:** **B** (To ensure safety, quality, and compliance)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0506`*

### 507. Occupational health and safety regulations primarily aim to:

- **A.** Increase productivity
- **B.** Protect the well-being of workers
- **C.** Reduce project costs
- **D.** Ensure project completion

**Answer:** **B** (Protect the well-being of workers)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0507`*

### 508. What is a contemporary issue facing engineers today?

- **A.** Traditional manufacturing processes
- **B.** Climate change and environmental sustainability
- **C.** Lack of education
- **D.** Limited career opportunities

**Answer:** **B** (Climate change and environmental sustainability)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0508`*

### 509. Which of the following is NOT a component of professional ethics in engineering?

- **A.** Honesty
- **B.** Integrity
- **C.** Competence
- **D.** Profit maximization

**Answer:** **D** (Profit maximization)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0509`*

### 510. The practice of engineering should prioritize:

- **A.** Individual interests
- **B.** Public welfare and safety
- **C.** Company profits
- **D.** Competition

**Answer:** **B** (Public welfare and safety)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0510`*

### 511. Which act regulates workplace health and safety in many countries?

- **A.** Clean Air Act
- **B.** Occupational Safety and Health Act (OSHA)
- **C.** Fair Labor Standards Act
- **D.** Environmental Protection Act

**Answer:** **B** (Occupational Safety and Health Act (OSHA))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0511`*

### 512. What is 'environmental impact assessment' (EIA)?

- **A.** A tool to analyze financial viability
- **B.** A process to evaluate the environmental effects of a proposed project
- **C.** A method for estimating project timelines
- **D.** A way to assess employee performance

**Answer:** **B** (A process to evaluate the environmental effects of a proposed project)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0512`*

### 513. Which organization is known for establishing ethical standards for engineers?

- **A.** National Society of Professional Engineers (NSPE)
- **B.** International Society for Technology in Education (ISTE)
- **C.** American Society of Civil Engineers (ASCE)
- **D.** Society of Automotive Engineers (SAE)

**Answer:** **A** (National Society of Professional Engineers (NSPE))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0513`*

### 514. Which ethical principle is concerned with the engineer's obligation to society?

- **A.** Accountability
- **B.** Confidentiality
- **C.** Public interest
- **D.** Competence

**Answer:** **C** (Public interest)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0514`*

### 515. What does 'whistleblowing' in an engineering context refer to?

- **A.** Reporting unethical or illegal activities
- **B.** Promoting team collaboration
- **C.** Conducting audits
- **D.** Fostering innovation

**Answer:** **A** (Reporting unethical or illegal activities)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0515`*

### 516. The concept of 'sustainable development' integrates which two main aspects?

- **A.** Environmental protection and economic growth
- **B.** Community engagement and profit generation
- **C.** Risk management and project timelines
- **D.** Regulatory compliance and technological advancement

**Answer:** **A** (Environmental protection and economic growth)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0516`*

### 517. What is a common method for risk assessment in engineering projects?

- **A.** SWOT analysis
- **B.** Cost-benefit analysis
- **C.** PEST analysis
- **D.** Fishbone diagram

**Answer:** **A** (SWOT analysis)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0517`*

### 518. The 'precautionary principle' in environmental management emphasizes:

- **A.** Delaying action until all evidence is available
- **B.** Taking action to prevent harm when there is uncertainty
- **C.** Focusing solely on economic factors
- **D.** Minimizing regulations on industries

**Answer:** **B** (Taking action to prevent harm when there is uncertainty)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0518`*

### 519. Which of the following is a key benefit of a strong ethical culture in engineering?

- **A.** Increased profit margins
- **B.** Improved public trust and reputation
- **C.** Reduced employee turnover
- **D.** Enhanced technical skills

**Answer:** **B** (Improved public trust and reputation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0519`*

### 520. Engineers have a duty to disclose potential conflicts of interest. This is an example of which ethical principle?

- **A.** Transparency
- **B.** Confidentiality
- **C.** Loyalty
- **D.** Fairness

**Answer:** **A** (Transparency)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0520`*

### 521. Which of the following factors should be considered when assessing the environmental impact of a project?

- **A.** Local wildlife and habitat
- **B.** Economic feasibility
- **C.** Project timeline
- **D.** Team size

**Answer:** **A** (Local wildlife and habitat)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0521`*

### 522. What is the role of an engineering professional in promoting occupational health and safety?

- **A.** To minimize costs
- **B.** To implement safety regulations and practices
- **C.** To maximize productivity
- **D.** To improve team dynamics

**Answer:** **B** (To implement safety regulations and practices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0522`*

### 523. In the context of engineering, what does 'corporate social responsibility' (CSR) entail?

- **A.** Focusing solely on profitability
- **B.** Contributing positively to society and the environment
- **C.** Minimizing regulations
- **D.** Increasing shareholder value

**Answer:** **B** (Contributing positively to society and the environment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0523`*

### 524. What is an essential step in the engineering design process to ensure ethical considerations?

- **A.** Finalizing the budget
- **B.** Conducting stakeholder analysis
- **C.** Developing technical specifications
- **D.** Drafting the project timeline

**Answer:** **B** (Conducting stakeholder analysis)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0524`*

### 525. Which of the following is NOT typically a responsibility of an engineering professional?

- **A.** Ensuring public safety
- **B.** Compliance with laws and regulations
- **C.** Engaging in fraudulent practices
- **D.** Upholding professional standards

**Answer:** **C** (Engaging in fraudulent practices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0525`*

### 526. The main goal of occupational health and safety programs is to:

- **A.** Improve production output
- **B.** Ensure a safe and healthy work environment
- **C.** Reduce project timelines
- **D.** Increase employee satisfaction

**Answer:** **B** (Ensure a safe and healthy work environment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0526`*

### 527. An engineer's professional judgment should be based on:

- **A.** Personal beliefs
- **B.** Scientific knowledge and experience
- **C.** Company policies only
- **D.** Market trends

**Answer:** **B** (Scientific knowledge and experience)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0527`*

### 528. What is a common approach to managing contemporary issues in engineering?

- **A.** Ignoring them
- **B.** Utilizing multidisciplinary teams
- **C.** Focusing only on technical solutions
- **D.** Delegating all decisions to management

**Answer:** **B** (Utilizing multidisciplinary teams)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0528`*

### 529. When was the Nepal Engineers' Association (NEA) established?

- **A.** 1960
- **B.** 1962
- **C.** 1970
- **D.** 1980

**Answer:** **B** (1962)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0529`*

### 530. What type of organization is the NEA?

- **A.** Government agency
- **B.** Independent nonprofit organization
- **C.** Private company
- **D.** Educational institution

**Answer:** **B** (Independent nonprofit organization)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0530`*

### 531. How many engineers does the NEA currently represent?

- **A.** 20,000
- **B.** 30,000
- **C.** 42,406
- **D.** 50,000

**Answer:** **C** (42,406)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0531`*

### 532. Who governs the NEA?

- **A.** A board of directors
- **B.** An elected executive council
- **C.** Government officials
- **D.** Member votes

**Answer:** **B** (An elected executive council)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0532`*

### 533. What is one of the key mandates of the NEA?

- **A.** Increasing government funding
- **B.** Promoting the development of science and technology
- **C.** Reducing membership fees
- **D.** Limiting engineering disciplines

**Answer:** **B** (Promoting the development of science and technology)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0533`*

### 534. What initiatives has the NEA established for Continuous Professional Development?

- **A.** NEA Career Center
- **B.** NEA Continuous Engineering Education (NEA CCEE)
- **C.** NEA Technology Hub
- **D.** NEA Skill Development Institute

**Answer:** **B** (NEA Continuous Engineering Education (NEA CCEE))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0534`*

### 535. Which center does NEA operate to promote entrepreneurship among young engineers?

- **A.** NEA Innovation Center
- **B.** NEA Business Incubation Center (NEA BIC)
- **C.** NEA Start-up Hub
- **D.** NEA Youth Engineering Center

**Answer:** **B** (NEA Business Incubation Center (NEA BIC))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0535`*

### 536. Which of the following is NOT a professional society coordinated by NEA?

- **A.** Agricultural Engineers (NSAE)
- **B.** Architects (SONA)
- **C.** Software Engineers (SWE)
- **D.** Mechanical Engineers (SOMEN)

**Answer:** **C** (Software Engineers (SWE))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0536`*

### 537. Which international organization is NEA a member of?

- **A.** World Federation of Engineering Organizations (WFEO)
- **B.** United Nations
- **C.** International Organization for Standardization (ISO)
- **D.** International Monetary Fund (IMF)

**Answer:** **A** (World Federation of Engineering Organizations (WFEO))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0537`*

### 538. What significant event did NEA mobilize engineers for after the April 25, 2015 earthquake?

- **A.** Fundraising for victims
- **B.** Rapid Visual Damage Assessment
- **C.** Reconstruction of buildings
- **D.** International aid coordination

**Answer:** **B** (Rapid Visual Damage Assessment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0538`*

### 539. How many engineers did NEA mobilize for the damage assessment after the earthquake?

- **A.** 1,000
- **B.** 2,000
- **C.** 3,500
- **D.** 5,000

**Answer:** **C** (3,500)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0539`*

### 540. NEA collaborates with which of the following to enhance the professional skills of engineers?

- **A.** Private corporations
- **B.** Government of Nepal, UNDP, and academic institutions
- **C.** Local NGOs only
- **D.** International businesses

**Answer:** **B** (Government of Nepal, UNDP, and academic institutions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0540`*

### 541. What type of training has NEA engaged in to support reconstruction efforts?

- **A.** Electrical engineering training
- **B.** Mason training on earthquake-resistant construction
- **C.** Computer software training
- **D.** Project management training

**Answer:** **B** (Mason training on earthquake-resistant construction)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0541`*

### 542. Which of the following is a goal of the NEA?

- **A.** Increasing membership fees
- **B.** Safeguarding the rights and interests of engineers
- **C.** Reducing engineering disciplines
- **D.** Limiting collaboration with international bodies

**Answer:** **B** (Safeguarding the rights and interests of engineers)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0542`*

### 543. NEA aims to promote which of the following among Nepalese engineers?

- **A.** Competition among professionals
- **B.** Fellowship, goodwill, and cooperation
- **C.** Individual interests
- **D.** Exclusive practices

**Answer:** **B** (Fellowship, goodwill, and cooperation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0543`*

### 544. NEA has functional bilateral relations with which of the following countries' engineering institutions?

- **A.** United States
- **B.** Japan, India, and Bangladesh
- **C.** Australia
- **D.** Germany

**Answer:** **B** (Japan, India, and Bangladesh)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0544`*

### 545. What major natural disaster prompted NEA's mobilization of engineers for damage assessment?

- **A.** Floods
- **B.** Landslides
- **C.** Earthquake
- **D.** Tsunami

**Answer:** **C** (Earthquake)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0545`*

### 546. The NEA was instrumental in establishing which regional engineering federation?

- **A.** Federation of Engineering Institute of South and Central Asia (FEISCA)
- **B.** Asian Engineers Association
- **C.** South Asian Engineering Council
- **D.** Pacific Engineers Federation

**Answer:** **A** (Federation of Engineering Institute of South and Central Asia (FEISCA))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0546`*

### 547. NEA’s initiatives include contributing to which of the following?

- **A.** Personal finance education
- **B.** Post-seismic assessment and training
- **C.** Recreational activities for engineers
- **D.** Non-engineering courses

**Answer:** **B** (Post-seismic assessment and training)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0547`*

### 548. What is one of the primary objectives of the NEA?

- **A.** To reduce engineering education costs
- **B.** To promote development of engineering science and technology in Nepal
- **C.** To limit the number of engineers in the country
- **D.** To increase foreign dependency in engineering

**Answer:** **B** (To promote development of engineering science and technology in Nepal)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0548`*

### 549. How does NEA aim to support Nepalese engineers?

- **A.** By restricting their professional activities
- **B.** By promoting fellowship, goodwill, and cooperation assistance among them
- **C.** By isolating them from international practices
- **D.** By focusing solely on civil engineering

**Answer:** **B** (By promoting fellowship, goodwill, and cooperation assistance among them)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0549`*

### 550. What is an objective of NEA regarding foreign dependency?

- **A.** To increase foreign engineering imports
- **B.** To end foreign dependency by utilizing national engineering manpower
- **C.** To encourage foreign engineers to work in Nepal
- **D.** To limit local engineering practices

**Answer:** **B** (To end foreign dependency by utilizing national engineering manpower)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0550`*

### 551. Which of the following is a goal of NEA related to professional ideals?

- **A.** To lower the standards of engineering practices
- **B.** To continuously enhance the highest professional ideals among its members
- **C.** To eliminate professional development opportunities
- **D.** To discourage participation in international engineering standards

**Answer:** **B** (To continuously enhance the highest professional ideals among its members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0551`*

### 552. NEA aims to develop relationships with which of the following?

- **A.** Local businesses only
- **B.** National governments
- **C.** International engineering associations and institutions
- **D.** Non-engineering organizations

**Answer:** **C** (International engineering associations and institutions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0552`*

### 553. When was the Nepal Engineering Council Act authenticated and published?

- **A.** 2055.11.27
- **B.** 2066.10.7
- **C.** 2056.1.1
- **D.** 2050.10.7

**Answer:** **A** (2055.11.27)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0553`*

### 554. What is the purpose of the Nepal Engineering Council Act?

- **A.** To establish a new university
- **B.** To regulate the engineering profession in Nepal
- **C.** To manage civil service appointments
- **D.** To create a new political party

**Answer:** **B** (To regulate the engineering profession in Nepal)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0554`*

### 555. Which section defines the term 'Council'?

- **A.** Section 1
- **B.** Section 2
- **C.** Section 3
- **D.** Section 4

**Answer:** **B** (Section 2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0555`*

### 556. What type of body is the Nepal Engineering Council established as?

- **A.** Non-governmental organization
- **B.** Autonomous body corporate
- **C.** Private limited company
- **D.** Public institution

**Answer:** **B** (Autonomous body corporate)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0556`*

### 557. Which act amended the Nepal Engineering Council Act?

- **A.** Public Service Act, 2066
- **B.** Republic Strengthening and Some Nepal Laws Amendment Act, 2066
- **C.** Constitution of Nepal, 2072
- **D.** Civil Code Act, 2074

**Answer:** **B** (Republic Strengthening and Some Nepal Laws Amendment Act, 2066)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0557`*

### 558. What does 'Prescribed' or 'as prescribed' refer to in the definitions?

- **A.** As specified in the Act
- **B.** As specified in the local government regulations
- **C.** As specified in the Rules made under this Act
- **D.** As specified by the Prime Minister

**Answer:** **C** (As specified in the Rules made under this Act)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0558`*

### 559. Who can be nominated as the Chairperson of the Nepal Engineering Council?

- **A.** Any citizen of Nepal
- **B.** An engineer nominated by the Government of Nepal
- **C.** A politician
- **D.** An engineer from a foreign country

**Answer:** **B** (An engineer nominated by the Government of Nepal)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0559`*

### 560. What does the term 'Engineering profession' encompass?

- **A.** Only civil engineering
- **B.** All technical fields
- **C.** Only engineering management
- **D.** The profession practiced by engineers with technical knowledge in specified subjects

**Answer:** **D** (The profession practiced by engineers with technical knowledge in specified subjects)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0560`*

### 561. Who is the Founder of NEC ?

- **A.** His Majesty The King Birendra Bir Bikram Shah Dev
- **B.** Sher Bahadur Deuba
- **C.** KP Oli
- **D.** Puspa Kamal Dhahal- parchanna sarkar

**Answer:** **A** (His Majesty The King Birendra Bir Bikram Shah Dev)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0561`*

### 562. Who was the first president of the Nepal Engineering Council (NEC)?

- **A.** Ram Babu Sharma
- **B.** Padma Bahadur Shahi
- **C.** Bindeshwor Yadav
- **D.** Shiw Mangal Giri

**Answer:** **A** (Ram Babu Sharma)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0562`*

### 563. Who was the first registrar of the Nepal Engineering Council (NEC)?

- **A.** Bindeshwor Yadav
- **B.** Ram Babu Sharma
- **C.** Shiw Mangal Giri
- **D.** Padma Bahadur Shahi

**Answer:** **A** (Bindeshwor Yadav)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0563`*

### 564. Who is the current president of the Nepal Engineering Council (NEC)?

- **A.** Padma Bahadur Shahi
- **B.** Ram Babu Sharma
- **C.** Bindeshwor Yadav
- **D.** Shiw Mangal Giri

**Answer:** **A** (Padma Bahadur Shahi)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0564`*

### 565. Who is the current registrar of the Nepal Engineering Council (NEC)?

- **A.** Shiw Mangal Giri
- **B.** Bindeshwor Yadav
- **C.** Padma Bahadur Shahi
- **D.** Ram Babu Sharma

**Answer:** **A** (Shiw Mangal Giri)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0565`*

### 566. How many executive committee members are there in the Nepal Engineering Council (NEC)?

- **A.** 15
- **B.** 21
- **C.** 25
- **D.** 30

**Answer:** **B** (21)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0566`*

### 567. How many executive committee members are there in the Nepal Engineering Association ? (NEA)?

- **A.** 15
- **B.** 21
- **C.** 25
- **D.** 30

**Answer:** **C** (25)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH10-0567`*
