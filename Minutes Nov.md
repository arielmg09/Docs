# MOC Minutes – Financial Models Validation and Monitoring

Dec 7, 2026 · @Ariel Gimenez

## Meeting details

Model Oversight Committee (MOC), Financial Models Validation and Monitoring. Meeting date: \[to confirm\]. Quorum was confirmed.

The transcript labels some speakers by initials and others only by a number or first name. Names in square brackets below are placeholders: please replace them with the correct initials before circulation.

| Transcript label | Name used in minutes | Role in this meeting |
| --- | --- | --- |
| JPM | JPM | Chair; led the agenda |
| DA | DA | MRM; presented the SAA model validation |
| HK | HK | Committee member (IRB / credit risk) |
| JP | JP | First line IRB monitoring; presented the IRB monitoring pack |
| NB | NB | First line IRB modelling |
| SPK\_3 | \[Sarah\] | Treasury / ICAAP |
| SPK\_4 | \[Ashika\] | MRM; co-presented ROVA and presented the Slotting Stress AMR |
| SPK\_8 | \[Sophia\] | MRM; co-presented ROVA and presented the Stress Credit Loss AMR |
| SPK\_5 | \[Nick\] | UK Fraud / Financial Crime Prevention; ROVA scenario owner |
| SPK\_10 | \[Tom\] | UK Fraud / Financial Crime Prevention |
| SPK\_9 | \[SPK\_9\] | Committee member (identity to confirm) |
| SPK\_11 | \[Andrew H\] | Risk Performance Manager, HWAM Investment team; SAA model owner |
| SPK\_13 | \[Andrew C\] | Credit; owner of credit-side actions |

Apologies: Louise.

## 1. Opening, apologies and previous minutes

JPM opened the meeting and outlined a full agenda: the ROVA fraud screening review, the first validation of a Wealth (HWAM) model (Strategic Asset Allocation), two AMRs (Stress Credit Loss and IPRE Slotting Stress), the IRB model monitoring pack, and the usual implementation management update. Apologies were received from Louise. Quorum was confirmed.

There were no open actions from the previous meeting. DA confirmed that the previous MOC minutes had not yet been circulated, as they were still under internal review. DA also noted that the actions arising from the Committee's self-assessment still need to be circulated.

**Action 1: DA / JPM to finalise and circulate the previous MOC minutes, together with the actions from the Committee self-assessment.**

Approval of the previous minutes was deferred to the next meeting, as they had not been circulated.

## 2. 2026 validation plan: year-end wrap-up

JPM presented the year-end position against the 2026 validation plan. Most material validations were delivered. The main exception is the Corporate Default Predictor Model (DPM), which moves to 2027 together with the second-generation Corporate PD model. A few smaller HWAM models will also be reviewed during 2027. Several Financial Crime Prevention (FCP) models were reviewed this year, including ROVA.

Points discussed:

- **Operational Deposits model.** This is the one item shown in red. Following a discussion with the model owner, it was agreed to carry out a full validation in 2027. Previous reviews covered only part of the model; the new scope will cover the whole model, including service classification and transaction counts. JPM proposed starting mid-2027 and finishing by the end of Q3. \[Sarah\] confirmed September 2027 is the latest acceptable date, as ILAAP work starts then.
- **Non-Maturing Deposits.** Being medium risk, this model will receive a review (not a full validation) in 2027.
- **Forecast model feeding the ICAAP.** \[Sarah\] noted that this model feeds the ICAAP, which is submitted in April. A February 2027 MOC date would clash with the model owner's ICAAP workload and could leave little time to act on findings. DA confirmed the review has started. It was agreed to discuss timing outside the meeting.
- **2027 plan.** HK noted that the Operational Deposit AMR appears as planned for October to November. JPM clarified that the slide shows the 2026 plan. The 2027 plan has been discussed within the team and is heavy, with significant IRB work and new AI model reviews. JPM will agree priorities with \[Will\].

**Action 2: MRM to schedule a full validation of the Operational Deposits model in the 2027 plan, starting mid-2027 and completing no later than September 2027.**

**Action 3: DA and \[Sarah\] to agree the timing of the ICAAP forecast model review and its MOC presentation, so that findings come out before the April ICAAP submission.**

**Action 4: JPM to agree 2027 validation plan priorities with \[Will\], given IRB and AI workloads.**

The Committee noted the 2026 validation plan wrap-up.

## 3. ROVA (real-time fraud payment screening): Phase 1 review

&#91;Sophia\] and \[Ashika\] presented the MRM review of ROVA, which screens every outbound payment (Faster Payments, CHAPS, SEPA and standing orders) in real time. Each payment is released, held for review by the Payment Verification team, or stopped. The engine and its data control points are built and run by Group. The review covered the UK layer only: scenario design and calibration, change governance, monitoring and data controls. \[Nick\] and \[Tom\] from UK Fraud attended.

The review is being done in two phases. Phase 1 is a general assessment; Phase 2 will look at individual scenarios in more depth. ROVA is designed to balance fraud prevention against customer friction, not to stop all fraud. Its main limit is the Board Risk Tolerance (BRT) for fraud losses.

**Outcome:** 14 findings (2 high, 9 medium, 3 low). Model quality score 19.25 (low quality). Materiality and complexity are both high, giving an overall model risk rating of **High**. Stakeholders agreed with all findings.

### How ROVA works

- Group defines the data control points (parameters, for example "days since the payee was first paid"). At the start of the review there were 3 data sources and 103 control points.
- The UK sets thresholds on those parameters, creating control instances (231 at review start).
- Instances combine into scenarios (112 at review start). A scenario triggers when a set number of its conditions are breached, and adds a score of, for example, 100 or 500 points.
- Scores add up per payment: up to 100 the payment goes through; 101 to 900 it is held for review; above 900 it is stopped automatically.
- Rules change often in response to new fraud patterns, so these counts are a snapshot. MRM reviewed 4 of the higher-impact scenarios in detail in Phase 1. JPM noted FCP rule details were kept off the slides for confidentiality.

### Performance, June to September 2026

- 60 frauds caught (£364k) and 79 frauds missed (£293k).
- Around 6,000 genuine payments were held at some point, about 100 held or stopped payments for each fraud caught.
- 42 of 72 active scenarios caught no fraud but generated around 45% of alerts.
- Missed fraud is mostly low value, as low-value payments are not held by design. ROVA does not keep data on payments that pass, so missed fraud and recall cannot be analysed at scenario level.

### Discussion

- **Group or UK findings.** \[SPK\_9\] asked whether the findings apply across Group. JPM explained that MRM reviewed the UK scenario and threshold layer, not the Group decision engine. \[Nick\] confirmed some findings roll up to Group, where the UK lacks visibility. JPM noted the report was also sent to Claire Wilson and Natalie Gill at Group for feedback.
- **Acceptable level of missed fraud.** HK asked whether there is an industry benchmark. JPM and \[Sophia\] confirmed the reference is the BRT, which has not been breached. \[Tom\] added that catching more low-value fraud would cost more in staff time and customer friction than the losses avoided. \[Nick\] noted the figures are gross payment values; the BRT is measured on net loss after refunds and loss-sharing with receiving banks.
- **Calibrating cut-offs.** \[SPK\_9\] suggested analysing the hold and stop cut-offs (for example 100 and 900) using false positive rates. JPM described this as a trade-off between precision and recall. \[Nick\] confirmed false positive rates are measured for every rule, but fraud is rare. Some "theoretical fraud" scenarios cover risks never yet seen and generate noise for long periods. The overall false positive ratio is under 0.5% of all payments.
- **Low-value test payments.** \[SPK\_9\] asked whether small initial payments followed by larger ones are detected. \[Nick\] confirmed these patterns are monitored and scores build up over repeated payments, although the first payment in a sequence is hard to detect.
- **New ML fraud model.** JPM asked whether the new machine-learning fraud model replaces the monitoring reports. \[Nick\] said it is a separate detection tool; the monitoring reports will move to Power BI.
- **Retiring noisy rules.** \[Nick\] said the ML model will only reduce false positives if poor rules are retired, and getting approval to remove them is essential. JPM and \[Tom\] noted the risk: retiring a high-value rule that has never caught fraud could be hard to defend if a large fraud then occurs. Removing such rules needs formal risk acceptance.
- **Operational cost.** The Payment Verification team (9 people) works about 120 alerts a day at around 17 minutes each. \[Nick\] noted the main delay is contacting customers. \[SPK\_9\] observed the bank may spend more on prevention than it saves, but the controls also show customers and the regulator that the bank acts on fraud.

### Findings

| Severity | Finding | Recommendation |
| --- | --- | --- |
| High | No metric, target or governance to judge the balance between fraud caught and false alerts; noisy scenarios are never formally reviewed while the BRT is not breached | Set an alert efficiency metric linked to the BRT; review operational cost and false positive volumes; periodically tune or retire non-performing scenarios |
| High | No standardised change analysis code. In one case the supporting evidence for a rule change showed a wrong figure (conservative, so the approval was not affected) | Standardise and version-control the change analysis code |
| Medium | Controls cannot be calculated when data is missing; undocumented default values are used and gaps are not tracked | Track missing data and document all default values |
| Medium | The UK cannot explain or calibrate Group-designed control calculations (rolls up to Group) | Obtain fuller documentation from Group on controls and ranges |
| Medium | Group changes to ROVA are notified informally, with no UK impact analysis | Formal notice, UK impact assessment, sign-off and release log |
| Medium | Key person risk: design, evidence, testing, implementation, monitoring and governance sit with one person (as seen in other FCP reviews) | Appoint a formal deputy and spread responsibilities |
| Medium | No formal post-implementation review of rule changes | Set success criteria and review each change after go-live |
| Medium | Monitoring SQL query leaves about 9% of alerts with no payment data, due to a 6-month time window in the join | Fix the query logic |
| Medium | Bi-weekly monitoring RAG colours rely on expert judgement, with no written thresholds or actions | Document thresholds and required actions |
| Medium | Monitoring history covers only 3 to 6 months and is overwritten, so trends and tuning effects cannot be seen | Retain monitoring history |
| Medium | No scenario inventory or change log; documentation gaps | Create a scenario inventory and change log; improve documentation |
| Low | The "hour of day" control is unclear and misstated in some documents (implementation is correct) | Clarify documentation |
| Low | Some ad hoc analysis in change reports used incomplete data (no effect on decisions) | Add completeness checks; version-control simulation code |
| Low | The three monitoring reports do not reconcile | To be resolved by the move to Power BI |

**Action 5: UK Fraud (\[Nick\]) to agree remediation plans and dates for the 14 ROVA findings, with priority on the two high findings, including a governance route for risk-accepting the retirement of non-performing scenarios.**

**Action 6: MRM to report Group feedback (Claire Wilson, Natalie Gill) on findings that roll up to Group, and to present Phase 2 of the review (in-depth scenario assessment) to a future MOC.**

The Committee noted the Phase 1 review outcome, with an overall model risk rating of High and 14 findings agreed by the business. No objections were raised and the Committee was content for the review to proceed to Phase 2. \[Confirm whether the Committee formally recommended ROVA for continued use.\]

## 4. Strategic Asset Allocation (SAA) model: initial validation

DA presented the initial validation of the SAA model, the first HWAM model validated by MRM. The model owner, \[Andrew H\] (Risk Performance Manager, HWAM Investment team), attended. \[Andrew H\] noted he will leave the organisation in mid-January 2027.

&#91;Andrew H\] explained that the SAA is the first step of the investment process. It uses capital market assumptions to set a neutral, long-term allocation that maximises return for a given level of risk across HWAM's 10 portfolios, from Defensive to Growth plus one full-equity (Adventurous) portfolio. Tactical asset allocation and stock selection follow, but are outside the model's scope, as is the suitability assessment.

### Scope and approach

- The model has been in use for a long time; this is its first validation, carried out as a full initial review.
- The optimisation engine is a third-party vendor tool. It was treated as a vendor component, so independent replication was not possible; it is a standard mean-variance style optimiser.
- Market index data comes from FactSet. MRM has no direct access, so the data process was reviewed with the model owner.
- Inputs, data sourcing, process controls and outputs were reviewed in full. Outputs are optimal asset class weights per strategy, with back-tested and projected returns and volatilities.

### Key assumptions discussed

- The model is built for long-run investing. It uses about 20 years of history and assumes cash returns of zero.
- Weights within each asset class are fixed over time.
- A "home bias" doubles the UK weight to reflect client preferences, familiarity and lower currency exposure. \[Andrew H\] clarified this does not make portfolios UK-heavy; US assets still dominate. DA found the assumption consistent with industry practice.
- DA considered behaviour under stress (inflation, interest rate and market stress). Given the long-term purpose, this is not a major concern. \[Andrew H\] confirmed that short-term market views are handled through tactical allocation, not the SAA.
- The weights are re-optimised annually with new data.

### Findings

No material concerns were found with the conceptual soundness or methodology. Four findings were raised:

- **High: Governance and SS1/23 alignment.** A single UK model owner document is needed, bringing all components together and setting out the monitoring process and decisions.
- **High: Implementation and data controls.** The process relies on several manual copy-and-paste steps between workbooks and the vendor tool. The review of results against prior-year runs should be formalised. DA noted that outputs are already well scrutinised by the investment team and the Investment Oversight Committee.
- **Low (two findings): Expected returns methodology.** Expected returns combine a building-block approach with historical volatility. These will be reviewed further in a second phase after the high findings are addressed.

**Outcome:** model quality Average; complexity and materiality Medium; overall model risk rating **Medium**. MRM recommended the model for approval. JPM noted the findings on documentation and governance were expected, as this is the model's first review under SS1/23.

**Action 7: HWAM model owner to remediate the two high findings (SS1/23-aligned model documentation and monitoring; implementation and data controls), with MRM to track progress.**

**Action 8: HWAM to confirm the new SAA model owner before \[Andrew H\] leaves in mid-January 2027.** \[Not raised in the meeting; included for the Chair to confirm.\]

The Committee approved the Strategic Asset Allocation model, subject to remediation of the findings raised.

## 5. Stress Credit Loss (SCL) model: Annual Model Review

&#91;Sophia\] presented the AMR of the Stress Credit Loss model, which estimates credit losses under stress scenarios for Pillar 2B and the ICAAP. The portfolio in scope is mainly retail private individuals (27% of total exposure). There were no model changes since the last review, so the AMR focused on the 15 open findings.

**Outcome:** 12 of 15 findings were closed. The quality score improved to 7.25 (Good). Materiality remains Medium, giving an overall model risk rating of **Medium**.

- Of the 5 medium findings, 4 were closed and 1 was downgraded to low. That finding stays open, as risk accepted, so it can be linked to the related PMA on credit losses.
- Of the 10 low findings, 8 were closed. Many were legacy or risk-accepted findings that now apply only to non-private-individual portfolios, so they were closed and moved to a separate log. HK confirmed this was largely an administrative tidy-up.
- Two low findings remain open: the default rate is calculated quarterly rather than over the IRB 12-month window; and ongoing monitoring should be enhanced to detect misalignment between model PDs and actual default rates.

### Discussion

- **Risk-accepted findings.** \[Sarah\] asked why a risk-accepted finding is shown as open. JPM explained it is the only way to link it to its PMA; the penalty for the finding and the credit for the PMA offset each other.
- **Oversight of risk acceptances.** \[SPK\_9\] asked how risk acceptances are governed. JPM confirmed they are tracked as open in the MRM inventory and reassessed at each review. High findings cannot be risk accepted. \[SPK\_9\] asked for more transparency on how risk acceptances are presented to the Board and ALCO, for example with a few worked examples, so a fall from 15 to 3 findings is not read simply as model improvement.
- **Model users and use.** \[Sarah\] suggested adding Treasury as a model user, as Treasury owns the ICAAP. \[Sarah\] also noted that EAD is static in the model but is forecast in the ICAAP, and the report should mention this. JPM agreed to update the report.
- **Model name.** HK noted the name "Stress Credit Loss model" can be confused with the full set of stress models, including in PRA discussions, and suggested a clearer name. Options such as "retail" or "non-IRB" were discussed but none fully fits the current scope. It was agreed to consider this further.

**Action 9: MRM to update the SCL AMR to list Treasury as a model user and to note that EAD is forecast in the ICAAP, though static in the model.**

**Action 10: \[SPK\_9\] / MRM to consider how risk-accepted findings are presented to the Board and ALCO, with examples, to improve transparency.**

**Action 11: Model owner and MRM to consider a clearer name for the SCL model to distinguish it from other stress credit loss models.**

The Committee recommended the Stress Credit Loss model for continued use.

## 6. IPRE Slotting Stress model: Annual Model Review

&#91;Ashika\] presented the AMR of the Slotting Stress model, an extension of the baseline slotting model that assesses credit risk under baseline and adverse macroeconomic scenarios. The model has not changed since the 2025 AMR. The review covered open and closed findings, whether model assumptions still hold, and slotting model monitoring. No new findings were raised.

**Outcome:** open findings fell from 7 to 3 (1 medium, 2 low). The quality score improved from about 10 to 8 and model quality remains Good. The overall model risk rating is **Medium**.

The open medium finding concerns data quality of the LTV component. NB confirmed the analysis was completed shortly after the review, so the finding should close soon.

### Discussion

- **Stated model use (slide 64).** \[Sarah\] noted that the model is currently used only for stress testing. Forecasting RWAs and expected loss is the future IRB state, as the bank is currently on the standardised approach. The report should reflect current use.
- **Performance period (slide 65).** \[Sarah\] noted performance is based on the 2025 ICAAP, while the 2026 ICAAP is now under way. NB agreed this timing should be reflected for next year.
- **Aligning AMRs.** NB suggested carrying out the Slotting Stress AMR at the same time as the stress PD AMRs next year, given the strong similarities in results. JPM agreed to reflect this in the 2027 plan.

**Action 12: MRM to correct the stated current use of the Slotting Stress model in the AMR (stress testing only; RWA and EL use is the future IRB state).**

**Action 13: MRM to schedule the 2027 Slotting Stress AMR alongside the stress PD AMRs, taking the ICAAP timing into account.**

**Action 14: First line (NB) to provide evidence to close the LTV data quality finding.**

The Committee recommended the IPRE Slotting Stress model for continued use.

## 7. IRB model monitoring (Q3 2026)

JP presented the quarterly IRB model monitoring pack, covering the rating models, PD models and slotting. Overall performance is stable. The main points were a falling corporate SME Gini, a real estate Gini affected by defaults following customer deaths, and continued migration from slotting (SPL) to corporate real estate.

### Rating models

**Corporate.** The overall Gini is unchanged from last quarter. It remains affected by the January 2026 default of a group of nine connected large corporate entities. JP highlighted a decline in the corporate SME Gini for the RFS component, seen at both rating step 2 and step 3. Volumes are low: about 32 default observations a quarter, or 13 to 14 unique customers. The drop is mainly due to two previously RC7 customers who defaulted and have now left the observation window. About 1% of corporate SME customers are rated RC7 or worse, with only one default within 12 months. Understanding step 2 ratings would require case sampling.

- HK expected Board challenge if the trend continues, and asked \[Andrew C\] whether JP could share example cases with Credit. \[Andrew C\] agreed.

**Real estate (property management, including SPL).** The Gini has deteriorated further. This is driven by unlikeliness-to-pay defaults raised after customers passed away: five customers in total, of which three strongly rated (one RC2, two RC3) drive the negative impact. Default volumes are about a third of the level of two to three years ago, so a few cases have a large effect. Excluding these customers, the Gini would be 63% this quarter and 70% last quarter.

- JP and NB were comfortable waiting for these cases to leave the observation window, expected gradually over the next two quarters. NB noted that monitoring standards require investigation after two consecutive reds, and the investigation found the cause was process-driven rather than a model weakness.
- HK challenged this reasoning but agreed branches cannot foresee a customer's death, and the result should recover. HK suggested considering whether the minimum of 20 defaults needed to assign a RAG rating is high enough, and consulting peers. HK also asked for more analysis of deceased versus non-deceased defaults over time.
- &#91;SPK\_9\] noted this could become a strategic issue if the bank grows later-life lending, and suggested checking vulnerable customer data to see whether earlier signs were available.
- &#91;Andrew C\] asked whether these borrowers were limited companies, where a shareholder's death should not normally cause a default, and whether the defaults were triggered appropriately. JP noted some UTPs were triggered late and were raised with Credit in Q1. JP will send the individual cases to \[Andrew C\].
- JP noted that, for non-SPL real estate, interest rate risk is becoming less dominant in value judgement ratings. Sustainability risk now has a slightly worse mean rating, but it alone drives only about 2.5% of ratings, against about 14% for interest rate risk. For SPL, interest rate risk remains the main driver.

### PD models

- **Large corporate:** unchanged. NB confirmed that monitoring metrics suited to a low default portfolio are being designed, and the model will be redeveloped in 2027.
- **Corporate SME:** performing well, apart from the Gini point above.
- **Real estate:** green and conservative. A new heterogeneity test fail (RC 3, 4, 5 and 7) is not a concern, as it is driven by very few defaults.
- DA asked when PDs should be reviewed if observed default rates keep falling. HK explained that PDs are through-the-cycle and reflect the long-run average back to 2007; they should not be revised simply because current defaults are low. A change would need a sustained period and agreement with the PRA.

### Slotting

Exposure is flat because customers continue to migrate from SPL to corporate real estate. Between March and September 2026, 8.1% of SPL customers moved to non-SPL corporate real estate, with only 2% moving the other way; over 12 months the figure was 16.7%.

- HK raised concern that branches may avoid the SPL definition (for example, by not taking available property collateral) because SPL capital costs are higher. HK noted this would not fit the bank's lending approach.
- &#91;Andrew C\] confirmed the action sits with Credit: a thematic review starting in Q1 2027 will investigate the causes and target branches where needed.
- DA asked why the "weak" slot holds 0%. JP explained that, by design, only RC7 or worse non-defaulted customers can enter it (nine for SPL as of October 2026), and the September 2025 model adjustments improved scores. The weak slot carries a 250% risk weight and 8% expected loss. HK added this pattern is common across banks.

**Action 15: JP to share example corporate SME cases behind the RFS Gini decline with Credit (\[Andrew C\]) ahead of the next Board monitoring pack.**

**Action 16: JP to send \[Andrew C\] the real estate default cases linked to customer deaths, to check whether the borrowers were limited companies and whether defaults were triggered appropriately.**

**Action 17: HK / first line to analyse deceased versus non-deceased defaults over time, and to consider (with peer input) whether the 20-default minimum for RAG ratings should be raised.**

**Action 18: Credit (\[Andrew C\]) to run a thematic review from Q1 2027 on SPL to corporate real estate migration and report findings to the Committee.**

The Committee noted the Q3 2026 IRB model monitoring results and approved the monitoring pack. \[Confirm formal approval was given.\]

## 8. Implementation management and close

The implementation management update was not covered before the meeting ended and is carried forward to the next MOC. JPM thanked attendees and closed the meeting.

The Committee noted that the implementation management item was deferred.

## Summary of decisions and actions

| Item | Subject | Committee decision |
| --- | --- | --- |
| 1 | Previous minutes | Deferred (not yet circulated) |
| 2 | 2026 validation plan wrap-up | Noted |
| 3 | ROVA Phase 1 review (risk rating High) | Noted; proceed to Phase 2 \[confirm continued use\] |
| 4 | Strategic Asset Allocation model (risk rating Medium) | Approved |
| 5 | Stress Credit Loss model AMR (risk rating Medium) | Recommended for continued use |
| 6 | IPRE Slotting Stress model AMR (risk rating Medium) | Recommended for continued use |
| 7 | IRB model monitoring Q3 2026 | Monitoring pack approved \[confirm\] |
| 8 | Implementation management | Deferred to next MOC |

| No. | Action | Owner |
| --- | --- | --- |
| 1 | Circulate previous minutes and Committee self-assessment actions | DA / JPM |
| 2 | Plan full Operational Deposits validation, mid-2027 to September 2027 | MRM |
| 3 | Agree timing of the ICAAP forecast model review ahead of the April submission | DA / \[Sarah\] |
| 4 | Agree 2027 validation plan priorities | JPM / \[Will\] |
| 5 | Remediation plans for the 14 ROVA findings, including a route to retire non-performing scenarios | UK Fraud (\[Nick\]) |
| 6 | Report Group feedback and present ROVA Phase 2 | MRM |
| 7 | Remediate the two high SAA findings | HWAM model owner |
| 8 | Confirm new SAA model owner before mid-January 2027 \[to confirm\] | HWAM |
| 9 | Update SCL AMR: Treasury as user; EAD forecast in ICAAP | MRM |
| 10 | Improve how risk-accepted findings are presented to the Board and ALCO | \[SPK\_9\] / MRM |
| 11 | Consider a clearer name for the SCL model | Model owner / MRM |
| 12 | Correct stated current use of the Slotting Stress model | MRM |
| 13 | Align 2027 Slotting Stress AMR with the stress PD AMRs | MRM |
| 14 | Evidence to close the LTV data quality finding | NB |
| 15 | Share corporate SME RFS Gini example cases with Credit | JP |
| 16 | Send real estate death-related default cases to Credit for review | JP |
| 17 | Analyse deceased vs non-deceased defaults; review the 20-default RAG minimum | HK / first line |
| 18 | Thematic review of SPL to corporate real estate migration from Q1 2027 | Credit (\[Andrew C\]) |
