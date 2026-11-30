# Week 1: MEAL Foundations

## 1. What MEAL means

- **Monitoring:** continuous, routine tracking of activities and outputs. *Are we doing what we planned, on time?*
  Example: checking daily that meals reach all 1,000 children on time.
- **Evaluation:** periodic, deeper assessment (baseline, midline, endline) of whether outcomes were achieved and why.
  Example: an endline study checking whether attendance rose from 70% to 85% because of the meals.
- **Accountability:** listening and responding to the people the programme serves (feedback and complaints mechanisms).
- **Learning:** using evidence to improve decisions and future programmes.

## 2. The results chain

| Level | Meaning | School feeding example |
| --- | --- | --- |
| Inputs | Resources we put in | Budget, food supplier, 5 field staff |
| Activities | What we do with them | Delivering meals to schools each morning |
| Outputs | What is directly delivered | 1,000 children receive a daily meal |
| Outcomes | Change for the people served | Attendance rises from 70% to 85% |
| Impact | Long-term change | Improved education levels in the community |

**What I learnt:** I first labelled "delivering meals" as an input. The test is: *resource we put in* = input; *action we take* = activity.

## 3. Data quality dimensions

| Dimension | Question | Example |
| --- | --- | --- |
| Accuracy | Is the value correct? | Wrong figure copied from a register |
| Completeness | Is anything missing? | 40 records with no age |
| Uniqueness | Is anything repeated? | Same child entered three times |
| Validity | Is the value possible / in the right format? | 1,200 attendees at a 900-pupil school |
| Timeliness | Is it available when needed? | March records arriving in June |
| Consistency | Do sources agree? | Report says 950 fed, tally sheets say 870 |
| Integrity | Is it free from manipulation or bias? | 100% attendance every day for six months |

**Standard response to a data quality issue:**
1. Flag the record and do not report it until resolved
2. Verify against source documents and the responsible staff
3. Correct it and record the change in a data cleaning log
4. Prevent recurrence (form constraints in Kobo, unique IDs, spot checks)

## 4. Monitoring findings and recommendations

**Scenario:** School feeding programme where 200 children were not receiving meals and meals were arriving late.

- **Findings:** 200 children not receiving meals; deliveries arriving after lunchtime.
- **Recommendations:** identify the affected children; investigate logistics challenges; review school lunchtime schedules; improve delivery planning.
- **Monitoring corrective actions:** track the number of children fed and delivery times after the changes, and compare with the baseline.

## 5. Excel

| Task | Formula |
| --- | --- |
| Count cells meeting one condition | `=COUNTIF(C:C,"Yes")` |
| Count cells meeting several conditions | `=COUNTIFS(B:B,"F",C:C,"Yes")` |
| Achievement percentage | `=achieved/target` (formatted as %) |
| Check a target | `=IF(E2>=0.8,"Target met","Target not met")` |

**What I learnt:** COUNTIF takes only one condition; for two or more use COUNTIFS. Criteria must match the data exactly ("F", not "Female").


## 6. Excel practice: school feeding data (completed)

Dataset: 10 children across 2 schools (Lodwar, Kakuma). Target: 80% receive a meal.

| Calculation | Formula | Result |
| --- | --- | --- |
| Total received meal | `=COUNTIF(D2:D11,"Yes")` | 7 |
| Kakuma girls received meal | `=COUNTIFS(B2:B11,"Kakuma",C2:C11,"F",D2:D11,"Yes")` | 2 |
| Total children | `=COUNTA(A2:A11)` | 10 |
| % received meal | `=F2/F4` | 70% |
| Target check | `=IF(F5>=80%,"Target met","Target not met")` | Target not met |
| Lodwar % | `=COUNTIFS(B2:B11,"Lodwar",D2:D11,"Yes")` / `=COUNTIF(B2:B11,"Lodwar")` | 80% |
| Kakuma % | `=COUNTIFS(B2:B11,"Kakuma",D2:D11,"Yes")` / `=COUNTIF(B2:B11,"Kakuma")` | 60% |

**What I learnt:**
- Excel needs double quotes ("Yes"), not single quotes.
- Include every condition in the question, even if a shorter formula gives the same number by chance.
- Point to cells (`=F2/F4`) instead of typing numbers, so results update when data changes.
- COUNTA counts all non-empty cells; start at row 2 to skip the header.
- **Disaggregation matters:** the overall 70% hid that Lodwar met the target and Kakuma did not.
- Say "percentage points" when comparing percentages (60% is 20 percentage points below 80%).

**Monitoring finding:** 70% of children (7/10) received a daily meal, below the 80% target. Lodwar met the target (80%, 4/5); Kakuma reached 60% (3/5), 20 percentage points below. In Kakuma, both missed meals were among boys (2 of 3 boys); to be verified given the small sample.

**Recommendations:**
1. MEAL team verifies Kakuma data against school registers and delivery records within one week.
2. Programme and logistics teams investigate causes in Kakuma (late deliveries, short supply, boys absent or arriving after meal time) and report back.
3. Agree corrective actions; MEAL tracks Kakuma meal coverage weekly, disaggregated by sex, until it reaches 80%.

**Week 1 status:** Complete
