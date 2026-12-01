# Business Forecast Model – DQM Review Report

Nov 4, 2026 · @Ariel Gimenez

## 1. Executive Summary

### 1.1 Purpose of the Review

This report sets out the first review by Model Risk Management (MRM) of the Business Forecast Model, an Excel-based tool used to produce five-year forecasts for Handelsbanken Wealth & Asset Management (HWAM). The review assessed the tool's classification, use, calculations and governance, in line with the Bank's \[insert policy name\] and PRA SS1/23. Following the review, the tool has been classified as a Deterministic Quantitative Method (DQM) rather than a model (Section 4).

### 1.2 Overall Conclusion

The Business Forecast Model is a simple Excel tool that forecasts the HWAM P&L using relatively simple assumptions and calculations. It has been in use within HWAM's Finance function \[for several years – confirm\] and supports HWAM's ICARA and PLC's annual Value in Use exercise.

MRM has not identified evidence that the tool is unreliable. However, MRM identified several areas that need enhancement to reduce the risk of calculation errors, to state assumptions clearly, and to ensure that the expert judgement applied is subject to an appropriate level of challenge and approval.

### 1.3 DQM Risk Rating

&#91;Insert rating, consistent with Section 8.\]

### 1.4 Summary of Key Findings

The review identified nine findings: one High, five Medium and three Low (Section 7.2). \[Update once the candidate findings are agreed with the owner.\]

The priority area is documentation, governance and controls (F1, High). MRM worked with the evidence provided, which was not sufficient to understand the governance process around the use of the DQM. Together, the lack of documentation, the limited governance details and the reliance on hard-coded assumptions make it difficult to demonstrate alignment with SS1/23 expectations on ownership, oversight, monitoring and accountability. Given the DQM's High materiality and its use in the ICARA and the Value in Use exercise, these gaps are collectively significant enough to warrant a High severity finding.

The remaining findings are specific weaknesses in assumptions, workbook structure and inputs, most of which would be resolved through the remediation of F1. MRM recommends that the owner remediates F1 within the next 12 months. The remediation should focus on formalising existing practices, improving the traceability of changes and of adjustments to inputs or assumptions, and creating a clear audit trail, rather than introducing entirely new processes.

## 2. Scope and Approach

### 2.1 Scope of Review

This is the first review of the Business Forecast Model. The review covers both versions of the tool (base case and upside forecast), which share the same structure and calculation logic. \[Confirm scope, e.g. the classification, specification, implementation and governance of the tool.\]

### 2.2 Out of Scope

&#91;To be completed, e.g. the appropriateness of individual management assumptions, or downstream processes such as ICARA and Value in Use.\]

### 2.3 Review Approach and Evidence Considered

No formal documentation was available for the DQM. The review was therefore based on the following evidence:

- Discussions with the DQM owner.
- The identification form completed by the owner.
- A review of the Excel file, covering all tabs except the stress scenario tabs, which are assessed separately.

&#91;Add any testing performed, e.g. recalculation or reasonableness checks.\]

## 3. DQM Overview, Use and Intended Purpose

### 3.1 DQM Description

The Business Forecast Model is an Excel-based tool that produces five-year forecasts of the profit and loss (P&L) of Handelsbanken Wealth & Asset Management (HWAM), together with other business forecasts. The tool is maintained in two versions that share the same structure and calculation logic and differ only in their underlying assumptions:

- **Base case forecast**, which represents the expected business outlook.
- **Upside forecast**, which aligns with the Bank's growth ambition.

The understanding set out in this report is based on discussions with the DQM owner, the identification form completed by the owner, and a review of the Excel file. No formal documentation was available for the DQM; this is addressed in Section 7.

**Workbook structure.** The Excel file is organised into the tabs below. The annual forecast covers 2026 to 2031, and the current year is also phased monthly. \[Confirm where the upside forecast is held, as it does not appear as a separate tab.\]

| Group | Tab | Purpose |
| --- | --- | --- |
| Inputs and assumptions | AUM (hidden) | Hard-coded AUM values as at September 2025, used as the forecast starting point. |
| Inputs and assumptions | Assumptions | Narrative notes on the main assumptions. Not linked to the calculation tabs. |
| Annual forecast | HWAM Base Case ICARA Scenarios | Annual operating P&L forecast for 2026 to 2031, covering AUM, yields, customers, income, costs and operating profit. |
| Annual forecast | HWAM Base Case | Appears to replicate HWAM Base Case ICARA Scenarios. Source of the forecast values in the "Summary" tab. |
| Annual forecast | Base ICARA | Annual customer acquisition and attrition forecast: customer numbers, average AUM per client, and inflows and outflows. |
| Annual forecast | Base Case | Appears to replicate Base ICARA. |
| Current year | Monthly Phased | Annual 2026 base case divided equally across the 12 months. |
| Current year | Monthly | Appears to replicate Monthly Phased. |
| Current year | 2026 P&L Revised | Monthly 2026 operating P&L, with actuals to June and forecast values from July. |
| Current year | Monthly Phased ICARA | Monthly 2026 operating P&L, cash, wind-down and capital metrics used for ICARA. |
| Outputs | Summary | Annual summary of the base case forecast, linked to the "HWAM Base Case" tab. |
| Outputs | Summary revised | As "Summary", but with 2026 linked to the "2026 P&L Revised" tab, so it reflects actuals to date. Values for 2027 onwards are the same as in "Summary". |
| Stress scenarios | ICARA S1, ICARA S2, S1 Summary, S2 Summary | Stressed versions of the ICARA scenario and their summaries. Assessed separately. |

### 3.2 Business Use and Intended Purpose

The DQM supports financial planning for HWAM. The owner has confirmed that its two versions serve distinct purposes:

- The base case forecast is used for ICARA capital and liquidity planning, and for the annual Value in Use exercise undertaken by Handelsbanken plc (PLC).
- The upside forecast is used as a benchmark against which HWAM's actual performance is assessed.

The DQM is run quarterly. \[Add examples of the other business forecasts produced, if they have separate uses.\]

#### 3.2.1 ICARA

The Internal Capital Adequacy and Risk Assessment (ICARA) is the process under the FCA's Investment Firms Prudential Regime (IFPR), set out in MIFIDPRU 7, through which an investment firm assesses whether it holds adequate own funds and liquid assets for the harms its business could cause, and plans for an orderly wind-down if needed. It is understood that HWAM, as an FCA-authorised investment firm, is subject to this requirement. \[Confirm with the owner.\]

The base case forecast supports the ICARA by projecting the HWAM P&L and its effect on capital and liquidity. The "Monthly Phased ICARA" tab rolls forward the cash balance and equity for the current year, compares own funds and liquidity against minimum requirements, and calculates wind-down amounts at 110%, 125% and 150% of a hard-coded value, assumed to be the estimated cost of an orderly wind-down. The "ICARA S1" and "ICARA S2" tabs apply stresses to the base case and are assessed separately.

**Validation observation.** The use of the DQM in the ICARA has not been clarified by the owner. In particular, MRM has not been able to confirm which outputs are reported in the ICARA, which tab they are taken from, what the hard-coded wind-down value represents and where it comes from, what the minimum requirements and BRT figures refer to, and how outputs are reviewed and approved before use.

#### 3.2.2 Value in Use

Value in Use is an accounting measure under IAS 36 *Impairment of Assets*. It is the present value of the future cash flows expected from an asset or a cash-generating unit (CGU). Each year, goodwill and certain intangible assets must be tested for impairment by comparing their carrying amount with their recoverable amount, which is the higher of Value in Use and fair value less costs of disposal. Any shortfall is recognised as an impairment loss. Under IAS 36, cash flow projections are normally based on the most recent management-approved budgets or forecasts, covering a maximum of five years, and are then extrapolated using a long-term growth rate and discounted.

The owner has confirmed that the base case forecast is used in the annual Value in Use exercise undertaken by PLC. It is assumed that the five-year base case provides the cash flow projections for HWAM as a CGU within PLC, possibly to support goodwill arising from the original acquisition of the business or PLC's investment in HWAM, and that operating profit is used as the basis for those cash flows. The discounting, terminal growth and comparison against carrying amount are assumed to be performed by PLC outside the tool.

**Validation observation.** Beyond confirming that the base case is used, the owner has not clarified how the DQM supports the Value in Use exercise. MRM has not been able to confirm which asset or CGU is tested, which outputs and tab are provided to PLC, whether adjustments are made outside the tool (for example, to convert operating profit into cash flows or to exclude future restructuring and enhancement costs, as IAS 36 requires), and whether the base case used is the same as for the ICARA.

### 3.3 Users and Downstream Dependencies

The DQM is owned by the Head of Finance Wealth (UKEW) and is used within the Finance function. Its outputs feed the ICARA capital and liquidity planning process, the annual Value in Use exercise undertaken by PLC, and the monitoring of HWAM's performance against the Bank's growth ambition. \[Confirm whether outputs feed any other models, DQMs or reports.\]

### 3.4 Materiality

The materiality of the DQM was assessed as High at the identification stage, based on information submitted by the owner. This assessment remains subject to review and confirmation by Model Risk Management. The classification of the tool as a DQM is assessed in Section 4.

## 4. Inventory Attestation and Classification

### 4.1 Inventory Record Accuracy

The inventory record for the Business Forecast Model reflects the information provided by the owner during the model identification phase. The record classifies the tool as a model and assigns a materiality of High. Beyond these fields, the record contains limited information on the tool's purpose, use, inputs and outputs. Following the classification assessment in Section 4.2, the inventory record requires updating to reflect the tool's classification as a DQM. \[Insert finding reference if the incomplete record is raised in Section 7.\]

### 4.2 DQM vs Model Classification Assessment

During the identification phase, the owner classified the Business Forecast Model as a model. Following discussions with the owner and a review of the Excel file, Model Risk Management has reassessed this classification against the Bank's \[insert policy name\], which distinguishes models from DQMs in line with PRA SS1/23.

The tool produces forecasts and relies on expert judgement-based assumptions. Both characteristics are consistent with the SS1/23 model definition and do not, in themselves, determine the classification. The determining factor is the nature of the processing performed by the tool.

The tool does not apply statistical estimation or any statistical, economic or financial technique to derive its outputs. Assumptions are hard-coded as fixed inputs, with some recorded and briefly explained in the "Assumptions" tab of the Excel file. The tool then applies simple arithmetic calculations to these inputs. For example, in the "HWAM Base Case ICARA Scenarios" tab, yearly closing Assets under Management (AUM) are calculated as the previous year's closing AUM plus inflows, less outflows, plus or minus market performance. Market performance is calculated by applying a fixed 5% market performance assumption to Multi Asset Funds (MAF), and outflows are calculated using an assumed annual rate of customer attrition.

The tool's outputs are therefore fully determined by its inputs, and the uncertainty in the forecasts arises from the assumptions rather than from the method used to process them. On this basis, the Business Forecast Model is classified as a Deterministic Quantitative Method (DQM). Given its High materiality and the use of its outputs in ICARA capital and liquidity planning and the annual Value in Use exercise, relevant aspects of the MRM framework are applied proportionately through this review.

&#91;Open point: confirm that the other calculation types in the tool are also arithmetic applications of fixed assumptions, and that the flow multiples and attrition rates are not produced by a separate analytical process.\]

### 4.3 Ownership Confirmation

The DQM is owned by the Head of Finance Wealth (UKEW). \[Confirm whether the owner has formally accepted ownership, e.g. through the identification form or the inventory attestation.\]

## 5. DQM Specification and Implementation Assessment

### 5.1 Inputs and Data Sources

The DQM uses the following inputs, all entered manually as hard-coded values:

- **Starting AUM:** AUM as at September 2025, held in the hidden "AUM" tab and assumed to remain static until the end of 2025. The 2025 closing AUM forms the 2026 opening AUM.
- **Current-year actuals:** monthly operating P&L actuals for January to June 2026, entered as values in the "2026 P&L Revised" tab.
- **Prior-year starting points:** 2025 income and cost levels, 2025 average wages and FTE, used as the base for most income and cost lines.
- **Economic and business parameters:** inflation, salary inflation, the own cash at bank interest rate, the protection income growth rate, the bonus growth rate and IT FTE, hard-coded in the "HWAM Base Case" tabs.
- **Bank-level inputs:** total Bank customer numbers and their growth, used to drive new customer numbers.
- **Historical analysis performed outside the tool:** customer acquisition over the last two years, historical margins, prior-year customer flows, three-year fee averages and the five-year historical average return of a balanced fund. These inform the assumptions but are not held in the workbook.

The workbook comments for MAF AMC income and wealth and tax advice income refer to separate schedules, which are not held in the workbook and were not provided for this review. \[Obtain the schedules and confirm how their figures enter the workbook.\]

&#91;Add data sources, how they are extracted, and any reconciliation to the general ledger or source systems.\]

### 5.2 Calculation Logic and Assumptions

The calculations follow a single flow: customer numbers and AUM drive income, FTE drives most costs, and operating profit is total income less total costs. The annual forecast is calculated in the "HWAM Base Case ICARA Scenarios" and "Base ICARA" tabs and then phased monthly for the current year. All calculations are arithmetic applications of the assumptions described below. The "Assumptions" tab records the rationale for most assumptions, but is not linked to the calculation tabs.

**Customers and AUM**

The customer and AUM forecast is the main driver of income. It is calculated annually for 2026 to 2031, with customers and flows in the "Base ICARA" tab and AUM in the "HWAM Base Case ICARA Scenarios" tab. For Multi Asset Funds (MAF), the logic follows these steps:

1. **Segment customers.** MAF customers are split into three segments aligned with the Bank's segmentation and assigned by CON-ID: Asset Rich Grey, High Income Professionals, and Other (all remaining individuals, corporates and trusts).
2. **Forecast new customers.** For Asset Rich Grey and High Income Professionals, new customers each year are a fixed share of total Bank customers (0.7% and 0.6% respectively), based on acquisition over the last two years. New customers therefore grow in line with the Bank's customer base, giving an "as is" view with no change in strategy. No new customers are forecast for Other.
3. **Convert new customers into inflows.** New customers are multiplied by the historical average deposit per customer, which grows with market growth.
4. **Forecast flows from existing customers.** Inflows and outflows from existing customers are calculated by applying rates based on prior-year actuals to the brought-forward MAF AUM. Outflows from closed accounts are based on an assumed annual rate of customer attrition.
5. **Apply market performance.** A fixed market growth rate of 5% is applied to MAF AUM. It is set as the lower of expected fund performance net of fees (5.4%) and the five-year historical average return of a balanced fund, unchanged from the prior forecast.
6. **Roll forward AUM.** Closing AUM is opening AUM plus inflows, less outflows, plus market performance. Each year's closing AUM becomes the next year's opening AUM. The starting point is AUM as at September 2025, from the hidden "AUM" tab, held static to the end of 2025.

Cash & Equivalents (C&E) and Segregated portfolios have no forecast flows and grow with inflation. TPD and SHB Pension are no longer used.

The generic formulas below reflect MRM's understanding from the workbook and the "Assumptions" tab, where *t* is the forecast year and *s* the customer segment.

| Component | Generic formula | Key assumption |
| --- | --- | --- |
| New customers | New(s,t) = a(s) × Bank customers(t) | a = 0.7% (Asset Rich Grey), 0.6% (High Income Professionals), 0 (Other) |
| Closed customers | Closed(s,t) = c × Customers(s,t−1) | c = annual attrition rate |
| Total customers | Customers(s,t) = Customers(s,t−1) + New(s,t) − Closed(s,t) | — |
| New customer inflows | Inflow new(s,t) = New(s,t) × Avg deposit(s,t) | Avg deposit(s,t) = Avg deposit(s,t−1) × (1 + g) |
| Existing customer inflows | Inflow existing(t) = i × MAF AUM(t−1) | i = prior-year inflow rate |
| Existing customer outflows | Outflow existing(t) = o × MAF AUM(t−1) | o = prior-year outflow rate |
| Market performance | Performance(t) = g × MAF AUM(t−1) | g = 5% |
| Closing MAF AUM | MAF AUM(t) = MAF AUM(t−1) + Inflows(t) − Outflows(t) + Performance(t) | MAF AUM(2025) = September 2025 AUM |
| Average AUM per client | Avg AUM(t) = MAF AUM(t) ÷ Customers(t) | — |
| C&E and Segregated AUM | AUM(t) = AUM(t−1) × (1 + π) | π = inflation |

&#91;Points to confirm with the owner: whether 0.7% and 0.6% are the share of Bank customers acquired each year (as assumed above) or a growth rate; how outflows from closed customers are calculated and whether they are separate from existing customer outflows; and whether market performance is applied to opening AUM, average AUM, or AUM after flows.\]

**Income**

Income is forecast line by line in the "HWAM Base Case ICARA Scenarios" and "HWAM Base Case" tabs. Each line carries a short comment in the workbook describing its nature. The table combines these comments with the forecast basis described elsewhere in the workbook.

| Income line | Description | Forecast basis |
| --- | --- | --- |
| MAF AMC income | Annual management charge on HWAM Multi Asset Funds for general clients. MAF are actively managed portfolios and carry a higher yield. | Yield, based on historical margins, applied to MAF AUM. The comment refers to a separate schedule. |
| C&E AMC income | Annual management charge on non-MAF assets held under custody and administration. Custody & Execution supports the full client offering and the advisory business, and offers potential conversion into MAF. | Yield applied to C&E AUM, which has no forecast flows and grows with inflation. |
| Segregated | Investment management fees on funds managed by HWAM through discretionary mandates. | Yield applied to Segregated AUM, which has no forecast flows and grows with inflation. |
| TPD | MAF annual management charge for clients originally sourced from independent financial advisers. This is a closed channel. | No longer used. Balances were fully redeemed in 2025. |
| SHB Pension | MAF annual management charge for employees who selected HWAM funds for their pension pots. | No longer used. Balances were fully redeemed in 2025. |
| ACD fees (BONY fees) | Fund fees charged by the third-party administrator. Before Handelsbanken became the Authorised Corporate Director (ACD), fund fees were received net of these charges. | No longer used. |
| Overseas custody fee | Charges for custody and administration of overseas clients' funds. | Three-year average starting point, growing with market growth. |
| Dealing | Commission on deals executed on behalf of clients. | Three-year average starting point, growing with market growth. |
| Interest receivable | Interest received on own bank balances. | Own cash at bank interest rate applied to an assumed average balance of £15m. |
| Client interest | Interest received on client balances. | \[Confirm basis.\] |
| Wealth and tax advice | Client wealth and tax advice fees, billed on a fixed fee or time cost basis. | 2025 income increased by inflation. The comment refers to a separate schedule. |
| Protection | Commission on insurance products advised on. | Hard-coded growth rate of 35%, kept flat across all years, described as based on historical growth. |

The TPD, SHB Pension and ACD fee lines are no longer used but remain in the workbook.

**Costs**

Costs are driven mainly by staff costs. They are forecast in four groups: staff costs, internal expenses, rent, and a further group of expenses with no sub-heading. Most lines follow the same pattern: a starting value based on the latest actuals, adjusted in the first forecast year where needed, and then increased each year by one of two inflation assumptions, "Salary inflation" for staff-related costs and "Inflation for non-staff costs" for all other costs.

*Staff costs*

Staff costs are estimated in two groups: revenue-generating non-branch functions and support functions. Salaries and benefits for each department (for example, Investment Management or Customer Proposition) are calculated as the department's FTE multiplied by its average salary:

Staff costs(d,t) = FTE(d,t) × Average salary(d,t), where Average salary(d,t) = Average salary(d,t−1) × (1 + Salary inflation)

FTE and starting average salaries are linked to a hidden tab of hard-coded values \[insert tab name\], which appears to hold the latest FTE counts and average salaries by area. FTE projections are static, except for a few areas with manual increases. Bonuses start from £200k proposed to the Remuneration Committee for 2025, plus a 34.95 \[confirm unit\] uplift for tax and benefits, and grow with FTE and inflation.

The "Assumptions" tab describes FTE as growing with customer numbers, at one CD per 150 customers and one support staff member per two CDs, with five financial crime FTE added in 2026 to support AML work and removed in 2027. This differs from the largely static FTE observed in the calculation.

*Internal expenses*

- **IT Development, IT Software Recharges, Group Charges and Support Costs** are based on the latest actual values, increased each year by the "Inflation for non-staff costs" assumption. The exception is IT Development, which is calculated as a fixed £1.3m less the previous year's "System upgrades and other one off" costs and the previous year's "IT Software Recharges". The basis for the £1.3m and for these deductions is not documented.
- **Staff costs in internal expenses** are calculated as IT FTE headcount multiplied by the average fully loaded cost per FTE. The average fully loaded cost is a hard-coded value, increased each year by salary inflation.

*Rent*

Rent is calculated as staff headcount multiplied by a price per head. The price per head is a hard-coded value, increased each year by the "Inflation for non-staff costs" assumption. The "Assumptions" tab describes this as a headcount recharge for both office locations.

*Other expenses*

A further group of expense lines is added to total costs without a sub-heading. These appear to include further premises-related expenses. Some lines are hard-coded values or numerical calculations with no clear rationale. The more significant lines, such as Computer Expenses and Purchased Services, are calculated as the previous year's value increased by the "Inflation for non-staff costs" assumption. One-off costs of £500k for AML remediation and £670k for system updates are forecast for 2026.

The "Other Expenses" line is calculated as the sum of this group of expenses and the internal expenses above, multiplied by 0.2 and 0.9. This is consistent with the "Assumptions" tab description of irrecoverable VAT (20% VAT, of which 90% is irrecoverable). However, the base includes internal expenses, such as Group Charges and recharges, which may not be subject to VAT.

*Depreciation and impairment*

&#91;Add the basis for depreciation and impairment.\]

*First-year adjustments*

Across the cost lines, the 2025 column or the first forecast year (2026) frequently includes hard-coded additions or subtractions. Some are explained in comments embedded in the Excel cells, but these are easily overlooked and are not recorded elsewhere. Subsequent forecast years apply only an inflation adjustment, so these first-year adjustments are carried through the whole forecast. Without documentation, they could go undetected by users and reviewers, and errors or outdated one-off items could persist across all forecast years.

*Points to clarify with the owner*

1. Whether FTE is forecast as static with manual increases, as observed in the calculation, or driven by customer numbers, as described in the "Assumptions" tab (see F5).
2. The unit of the 34.95 bonus uplift.
3. The basis for the £1.3m in the IT Development calculation and the reason for deducting the previous year's one-off and IT Software Recharge costs.
4. The nature of the unlabelled expense group, and the rationale for the hard-coded values and numerical calculations within it.
5. Why internal expenses are included in the base for the "Other Expenses" irrecoverable VAT calculation.
6. A list of the hard-coded first-year adjustments across all cost lines, with their rationale.
7. The basis for depreciation and impairment.

**Current-year phasing and actuals**

- The "Monthly Phased" tab divides the annual 2026 base case equally across the 12 months.
- The "2026 P&L Revised" tab shows the 2026 annual forecast, linked to the "HWAM Base Case ICARA Scenarios" tab, alongside the monthly operating P&L. January to June are populated with actual values; July to December use simple formulas and links to other tabs. The tab appears to be updated with actuals as they become available. \[Confirm with the owner.\]

**ICARA capital and liquidity view**

The "Monthly Phased ICARA" tab extends the current-year operating P&L into capital and liquidity measures:

- Cash at central bank is rolled forward using the monthly cashflow to give total cash movement and the cash balance.
- Wind-down amounts are calculated at 110%, 125% and 150% of a hard-coded value with no documented source. The cash balance divided by this value gives the "% over liquid assets".
- The equity balance is shown, together with wind-down as a percentage of own funds.
- A summary table feeds the "Capital Forecast 2026" chart, covering minimum requirements, own funds and liquidity under the updated base and the base case, divergence, and BRT. \[Confirm what the hard-coded wind-down value represents and what BRT refers to.\]

**Stress scenarios**

&#91;To be completed: ICARA S1 and S2 scenarios and their summaries.\]

### 5.3 Outputs and Their Use

The DQM produces the following outputs:

- **Annual P&L summary** ("Summary revised" tab): average AUM, investment and other income, external and internal costs, depreciation and impairment, total costs, operating profit and FTE for each forecast year, with annual growth rates. The 2026 figures link to the "2026 P&L Revised" tab and so combine actuals to June with the forecast for the rest of the year. Figures for 2027 onwards are the same as in the "Summary" tab, which links to the "HWAM Base Case" tab.
- **P&L and AUM forecasts and charts:** total income, total expenses and profit before tax; AUM by MAF, C&E and Segregated; and the AUM mix.
- **Current-year monthly P&L** ("2026 P&L Revised" tab), combining actuals and forecast.
- **ICARA capital and liquidity metrics** ("Monthly Phased ICARA" tab): cash balance, wind-down amounts, own funds and liquidity against minimum requirements, and the "Capital Forecast 2026" chart.

These outputs feed ICARA capital and liquidity planning, the annual Value in Use exercise, and performance monitoring against the upside forecast. \[Confirm which tabs are used as the source for each downstream use.\]

### 5.4 Implementation Testing

In the absence of documentation, MRM tested the DQM against its own understanding of the calculations (Sections 5.1 to 5.3). Testing focused on the 2026 forecast columns. Lines were selected for their materiality: staff costs, as the largest share of total costs, and AUM and investment income, as the main drivers of income. Other expenses were also reviewed. MRM traced the formulas for these lines across the "HWAM Base Case ICARA Scenarios" and "Base Case" tabs and the hidden tabs holding the latest 2025 values. Because the calculations are simple, MRM recalculated the results directly against the workbook rather than in a separate file. Annotated screenshots showing each calculation step and how results link to other cells and tabs are included in Appendix B.

| Test | Scope and sample | Approach | Result | Finding |
| --- | --- | --- | --- | --- |
| Formula integrity | AUM, investment income, staff costs and other expenses, 2026 forecast | Reviewed formulas for consistency across rows and years, and traced precedents across tabs, including hidden tabs | Formulas are consistent. Some lines contain hard-coded values for assumptions or adjustments; in many cases these are explained only in cell comments. | F7, F9 |
| Recalculation | MAF AUM roll-forward and MAF AMC income, 2026 | Recalculated from the inputs and compared with the workbook | Consistent with the workbook. No exceptions. | – |
| Input traceability | Inputs to the lines above, including the hidden tabs with 2025 values | Traced inputs to their source cells and tabs, and compared them with the "Assumptions" tab | Inputs are hard-coded, and several appear to be historical data with no documented source. The "Assumptions" tab is not linked to the calculations. Reconciliation to source systems was not performed, as the sources are not documented. | F3, F5, F7 |
| Output traceability | Summary tabs | Traced summary outputs back to the calculation tabs | Consistent. No exceptions. | – (see F6) |
| Current-year phasing | "Monthly Phased" and "2026 P&L Revised" | Checked that the monthly figures add up to the annual figures | Accurate. No exceptions. | – |
| Reasonableness | "Summary revised" | Checked year-on-year growth across the forecast | Consistent. No exceptions. | – |

No exceptions were found in the numeric results, and MRM has not identified evidence that the calculations are incorrect. The concerns relate to how the inputs are managed: hard-coded values and adjustments without a documented source, historical data whose origin is not recorded, and an "Assumptions" tab that does not act as the single source of inputs. The assumptions themselves appear reasonable and simple, but the quality of their documentation needs to improve (F3).

The following were not tested: the ICARA capital and liquidity metrics (cash roll-forward and wind-down amounts), the figures reported in the ICARA or provided to PLC, sensitivity analysis of the assumptions, the stress scenario tabs, and the appropriateness of individual management assumptions.

## 6. DQM Governance

The governance arrangements for the DQM are not transparent. MRM worked with the evidence provided, which was not sufficient to understand the governance process around the use of the DQM. No documentation of roles, approval processes, controls or monitoring was available. This section sets out what MRM was able to observe and what remains unclear. These gaps are raised together with the absence of documentation in finding F1.

### 6.1 Roles and Responsibilities

The DQM is owned by the Head of Finance Wealth (UKEW) and is used within the Finance function. Beyond ownership, roles are not defined or documented. MRM has not been able to establish who updates the workbook each quarter, who sets and approves the assumptions, or who reviews and signs off the outputs before they are used in the ICARA and the Value in Use exercise.

### 6.2 Documentation

No formal documentation exists for the DQM. Limited explanations of some assumptions are recorded in the "Assumptions" tab and in comments embedded in individual cells. Neither is linked to the values used in the calculations (F5, F9).

### 6.3 Change Management and Version Control

No change management or version control process has been evidenced. The workbook is rolled forward each quarter, with values and formulas updated manually. It contains near-identical tabs and lines no longer in use (F6, F8), and changes to assumptions and first-year adjustments are recorded, at most, in cell comments. It is unclear whether previous versions are kept or how changes are reviewed.

### 6.4 Access and User Controls

The evidence provided did not show where the workbook is stored or who can access or edit it, and no access restrictions or workbook controls were evidenced. Key inputs are hard-coded within calculation lines or held in a hidden tab, rather than separated from the calculations (F7, F9).

### 6.5 Ongoing Monitoring

No formal monitoring process has been evidenced. Some comparison of actuals against forecast appears to happen informally: the "2026 P&L Revised" tab replaces forecast values with actuals as they become available, and the "Assumptions" tab compares MAF flows to September 2025 with the forecast. However, there are no documented metrics, thresholds, frequency or reporting, and no evidence of how the results are used to review assumptions. The forums where outputs are presented and challenged, for example as part of the ICARA or PLC's Value in Use review, are not known.

## 7. Limitations and Findings

### 7.1 Known Limitations and Compensating Controls

&#91;To be completed: limitations acknowledged by the owner and any compensating controls.\]

### 7.2 Findings and Recommendations

The table summarises the findings. Each finding is then described below. F1 is confirmed; the others are candidates to be confirmed with the owner.

Severity ratings use the following scale \[align with the Bank's MRM rating scale\]:

- **High:** a weakness that could lead to materially wrong outputs or a significant governance failure. To be fixed as a priority.
- **Medium:** a weakness that could reduce the reliability or control of outputs. To be fixed within an agreed timeframe.
- **Low:** a minor weakness with limited effect. To be fixed as good practice.

| ID | Finding | Severity | Status | Owner | Due date |
| --- | --- | --- | --- | --- | --- |
| F1 | No documentation, governance or controls | High | Confirmed | Head of Finance Wealth (UKEW) | \[Within 12 months of the report date\] |
| F2 | Inventory record incomplete and misclassified | Low | Candidate | Head of Finance Wealth (UKEW), with MRM | \[TBC\] |
| F3 | Assumptions not supported by evidence | Medium | Candidate | Head of Finance Wealth (UKEW) | \[TBC\] |
| F4 | Customer segmentation mapping not refreshed | Low | Candidate | Head of Finance Wealth (UKEW) | \[TBC\] |
| F5 | "Assumptions" tab not linked to calculations | Medium | Candidate | Head of Finance Wealth (UKEW) | \[TBC\] |
| F6 | Near-identical tabs feeding different outputs | Medium | Candidate | Head of Finance Wealth (UKEW) | \[TBC\] |
| F7 | Hard-coded inputs without a documented source | Medium | Candidate | Head of Finance Wealth (UKEW) | \[TBC\] |
| F8 | Outdated references and unused lines | Low | Candidate | Head of Finance Wealth (UKEW) | \[TBC\] |
| F9 | Hidden first-year adjustments in cost lines | Medium | Candidate | Head of Finance Wealth (UKEW) | \[TBC\] |

#### F1 – No documentation, governance or controls

- **Context:** The DQM is a simple Excel tool that forecasts the HWAM P&L using relatively simple assumptions and calculations. It has been in use within HWAM's Finance function \[for several years – confirm\], and its base case forecast supports HWAM's ICARA and PLC's annual Value in Use exercise. Its materiality is High.
- **UKRM assessment:** MRM has not identified evidence that the tool is unreliable. However, MRM worked with the evidence provided, which was not sufficient to understand how the DQM is documented, governed and controlled. There is no documentation of how the DQM works. Roles, the approval of assumptions and outputs, and the forums where outputs are challenged are not documented. No change management, version control, access controls or monitoring have been evidenced (Section 6). Assumptions are hard-coded without a clear statement of their basis. Together, these gaps make it difficult to demonstrate alignment with SS1/23 expectations on ownership, oversight, monitoring and accountability. Findings F3 and F5 to F9 are specific examples of these gaps.
- **Impact and risk:** The calculations are simple, but they rely on many manual inputs and judgement-based assumptions. Without documentation and a clear audit trail, calculation errors or changes to inputs could go undetected, and expert judgement could be applied without appropriate challenge and approval. Because the outputs are used in the ICARA and the Value in Use exercise, such errors could affect regulatory and financial reporting. Knowledge of the tool also sits with a few people.
- **Severity:** High. Taken individually, the gaps are moderate, but given the DQM's materiality and uses, they are collectively significant enough to warrant a High severity finding.
- **Recommendation:** The owner should remediate this finding within 12 months. The focus should be on formalising existing practices rather than introducing entirely new processes:
  1. **Documentation:** document how the DQM works (purpose, uses, structure, inputs, calculations, outputs and limitations), including a clear statement of each assumption and its basis.
  2. **Governance:** record who prepares, reviews and approves the forecast, and how assumptions and expert judgement are challenged and approved.
  3. **Traceability:** keep a record of changes to the workbook and of adjustments to inputs or assumptions, with their rationale, to create a clear audit trail.
  4. **Monitoring:** formalise the existing comparison of forecast against actuals, and record how the results inform the assumptions.

  The owner should provide MRM with a remediation plan and milestones by \[date\]. Progress will be tracked by MRM and reported to the Model Oversight Committee. F3 and F5 to F9 should be addressed within this plan.

#### F2 – Inventory record incomplete and misclassified

- **Context:** The inventory is the Bank's record of models and DQMs and is the basis for MRM oversight.
- **UKRM assessment:** The record classifies the tool as a model and holds little information on its uses, inputs and outputs.
- **Impact and risk:** This has already happened. It does not affect the tool's outputs, but oversight and reporting rely on an inaccurate record. It is easy to fix.
- **Severity:** Low.
- **Recommendation:** Update the record with the DQM classification, confirmed materiality, uses, outputs and owner.

#### F3 – Assumptions not supported by evidence

- **Context:** The forecast is driven entirely by assumptions, such as market growth, customer flows, yields and inflation.
- **UKRM assessment:** Assumptions are hard-coded. Some have a brief, mostly qualitative explanation in the "Assumptions" tab; others have none. No evidence, such as data, analysis or approval, is kept to support the values.
- **Impact and risk:** Likely, as each quarterly update relies on judgement with no record. Unsupported assumptions could make the forecast too optimistic or too cautious, which would directly affect ICARA capital and liquidity figures and the Value in Use. Without evidence, assumptions cannot be challenged effectively.
- **Severity:** Medium.
- **Recommendation:** Keep an assumptions register showing each value, its source or evidence, the rationale, who approved it and when it was last reviewed. Start with market growth, customer flows and attrition, and yields.

#### F4 – Customer segmentation mapping not refreshed

- **Context:** Customer inflows and outflows are forecast by customer segment.
- **UKRM assessment:** The "Assumptions" tab states that the customer mapping to segments has not been refreshed, so metrics from the previous forecast are reused.
- **Impact and risk:** Possible. Over time, outdated segments could misstate customer flows and AUM. The current impact appears limited, as MAF flows to September 2025 were close to forecast (−£43m against −£45m).
- **Severity:** Low.
- **Recommendation:** Refresh the mapping, or record why a refresh is not needed, and set how often it should be reviewed.

#### F5 – "Assumptions" tab not linked to calculations

- **Context:** The "Assumptions" tab is the only place where assumptions are explained.
- **UKRM assessment:** The tab is not linked to the calculation tabs, where values are entered separately. MRM found at least one difference: the tab describes FTE as growing with customer numbers, while the calculation keeps FTE largely static.
- **Impact and risk:** Likely, and already observed. Readers relying on the tab may misunderstand the forecast, and assumptions could be reviewed or approved while different values are used in the calculations.
- **Severity:** Medium.
- **Recommendation:** Make the "Assumptions" tab the single source of inputs, linked to the calculations, or check at each update that it matches the values used. Resolve the FTE difference.

#### F6 – Near-identical tabs feeding different outputs

- **Context:** Outputs are used for ICARA, the Value in Use exercise and performance monitoring.
- **UKRM assessment:** "HWAM Base Case" feeds the summary tabs, while the near-identical "HWAM Base Case ICARA Scenarios" feeds the current-year P&L. Other apparent duplicates also remain in the workbook.
- **Impact and risk:** Possible at each quarterly update, if one tab is changed and the other is not. Outputs would then be inconsistent, and it would be unclear which figures are correct.
- **Severity:** Medium.
- **Recommendation:** Keep one master base case tab, link all outputs to it, and remove or clearly label superseded tabs.

#### F7 – Hard-coded inputs without a documented source

- **Context:** Several key inputs are typed directly into the workbook.
- **UKRM assessment:** The wind-down value in "Monthly Phased ICARA" has no documented source. Starting AUM sits in a hidden tab. MAF AMC and wealth and tax advice income refer to separate schedules that were not provided.
- **Impact and risk:** Possible. A wrong or out-of-date input would flow straight into the outputs, and the wind-down value directly affects ICARA liquidity measures. Without a source, such errors are hard to detect.
- **Severity:** Medium.
- **Recommendation:** Record the source and date of each hard-coded input, unhide or clearly label input tabs, and keep the external schedules with the workbook.

#### F8 – Outdated references and unused lines

- **Context:** The workbook is rolled forward from previous forecasts.
- **UKRM assessment:** Some assumptions refer to past periods, such as the 2025 bonus starting point. Income lines no longer in use (TPD, SHB Pension and ACD fees) remain in the workbook.
- **Impact and risk:** Possible. There is a small risk that outdated values are carried forward, and unused lines make the workbook harder to review.
- **Severity:** Low.
- **Recommendation:** Review dated assumptions at each forecast cycle and remove unused lines.

#### F9 – Hidden first-year adjustments in cost lines

- **Context:** Most cost lines start from the latest actuals and then grow by inflation.
- **UKRM assessment:** The 2025 or 2026 column often contains manual additions or subtractions within the formulas, explained only in cell comments, if at all.
- **Impact and risk:** Likely. Because later years only add inflation, an error in a first-year adjustment carries through all five forecast years. These adjustments are easy for users and reviewers to miss.
- **Severity:** Medium.
- **Recommendation:** Move first-year adjustments to a visible adjustments area with a description and rationale for each, include them in the documentation, and review them at each update.

## 8. DQM Risk Rating

&#91;Insert rating using the Bank's DQM rating scale.\]

### 8.1 Rating Rationale

&#91;To be completed, drawing on materiality (Section 3.4) and findings (Section 7.2).\]

## 9. Review Conclusions and Next Review

### 9.1 Conclusion

&#91;To be completed.\]

### 9.2 Next Review Date or Trigger

&#91;Insert next review date per the Bank's DQM review frequency, and any events that would trigger an earlier review.\]

## Appendices

### Appendix A: Documents Reviewed

- DQM identification form, completed by the owner.
- Business Forecast Model Excel file (tabs listed in Section 3.1).
- &#91;Add any other documents or evidence.\]

### Appendix B: Testing Details

**Recalculation results**

| Line | Year | MRM recalculation | Workbook | Difference |
| --- | --- | --- | --- | --- |
| MAF AUM (closing) | 2026 | \[£\] | \[£\] | Nil |
| MAF AMC income | 2026 | \[£\] | \[£\] | Nil |

**Annotated screenshots**

- Figure 1: MAF AUM roll-forward, "HWAM Base Case ICARA Scenarios" tab. \[Insert screenshot.\]
- Figure 2: MAF AMC income calculation. \[Insert screenshot.\]
- Figure 3: Staff costs calculation, including the link to the hidden FTE and salary tab. \[Insert screenshot.\]
- Figure 4: Other expenses calculation, including the irrecoverable VAT line. \[Insert screenshot.\]
