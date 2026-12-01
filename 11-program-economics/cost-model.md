# cost-model

## Cost Model

# ITAI 3375  Lab 13  Curation Program Cost Model


### Your name: Willie Breaux


### Program: Benchmark Dataset Repository


### HOW TO USE THIS SHEET

**Type your own numbers into the yellow cells only. Totals and the three year view calculate themselves.**

**Year one is build. Years two and three are maintenance, which is the cost most people forget.**

**State every assumption in column F. A number with no stated assumption earns no marks.**

| Cost line | Year 1 | Year 2 | Year 3 | Three year total | Your assumption |
|---|---|---|---|---|---|
| Staff salaries | 29500 | 19200 | 16700 |  | ESTIMATE. Half-time curator at $33,000 base plus 28 percent benefits = $42,240, plus student workers (600 hrs yr1, 450 after) at $13.00 to $13.80. Total personnel $50,040 in year one. Of that, $20,500 is allocated to the quality assurance, maintenance, rework, coordination and training lines below, so THIS LINE CARRIES ONLY THE REMAINING PRIMARY CURATION WORK. Counting those hours in both places would overstate the total. Curator rate set below the Texas 10th percentile for Data Quality Analyst II ($67,938, Salary.com, 1 Nov 2026) because public community college pay sits under private market. Student rate from the UHCL student hourly schedule ($8.00-$13.50, effective 09/01/2023), used as a proxy because HCC's current schedule is not public. |
| Contract or vendor labeling | 0 | 0 | 0 |  | ESTIMATE: zero, and deliberately so. This program curates existing public datasets rather than creating new annotated ones, so there is no external labeling to buy. If a locally collected dataset is added later, my own timed pilot of 2.4 minutes per item at $22 per hour would be the costing basis, not a vendor quote. I have left this at zero rather than padding it. |
| Tools and licences | 2400 | 2400 | 2500 |  | ESTIMATE. The program runs on open-source tooling (pandas, Great Expectations) and a free education-tier code host. This covers a documentation host and miscellaneous licenses. The tooling cost did not disappear, it moved into staff time, which is why the people lines dominate this model. |
| Storage and compute | 1200 | 1500 | 1800 |  | ESTIMATE. The whole collection is under 2 GB; the largest dataset in it is about 4 MB. Storage and processing at this scale cost almost nothing. The template's example assumed a far larger collection. Infrastructure is not the constraint on this program. People are. |
| Legal and licensing review | 6000 | 3100 | 3200 |  | ESTIMATE. Year one is 16 hours establishing the review process plus 8 datasets at 3 hours each, at $150/hr for institutional counsel time. Front-loaded because the process is built once. Later years cover four new datasets plus escalations. This line is real: in my own work this term I found one dataset whose public-domain dedication had no recorded author, and a second source whose terms of service prohibited the use I had planned. |
| Training | 2800 | 1700 | 1700 |  | ESTIMATE. Year one is 24 hours of guideline authoring at $45, onboarding six student workers at 4 hours each at $13, and $1,800 in course fees for the curator. Later years are refresher training and new student onboarding only. |
| Quality assurance | 8000 | 9000 | 10200 |  | ESTIMATE. Roughly 20 hours of structured review per dataset release, plus 6 hours per year re-auditing each dataset already held, at a blended $30/hr. THIS LINE GROWS EVERY YEAR because the collection grows. The template's example held quality assurance flat for three years, which is only true if the collection stops growing. |
| Ongoing maintenance and refresh | 1500 | 8500 | 11500 |  | ESTIMATE. Twelve hours per dataset per year: six scheduled (link and license checks, re-running quality checks, documentation updates) and six reactive (defect reports and user questions). Year one is NOT zero, unlike the template's example, because a dataset released in month three needs maintaining by month twelve. It is small in year one only because the collection is still small. By year three this line is 7.7 times its year one size. |
| Rework and reprocessing | 3500 | 4500 | 4800 |  | ESTIMATE. ADDED LINE, not in the provided template, because the assignment requires rework explicitly and the template has no row for it. Reprocessing when a guideline changes, a source shifts, or a defect is found after release. Budgeted at 7 percent of the personnel pool. Basis: across ten pieces of work on one dataset this term I had to redo three after finding a measurement or filter error, a 30 percent rework rate on individual tasks. I assumed a mature program does better than a student does, which may be optimistic. |
| Coordination and alignment | 6500 | 7500 | 7000 |  | ESTIMATE. ADDED LINE, not in the provided template, for the same reason. Time aligning with instructors, counsel, IT and the registrar on what gets curated, what may be released, and who may access it. Budgeted at 13 percent of the personnel pool. THIS IS THE NUMBER I AM LEAST CONFIDENT IN. I have no measured basis for it, only a count of seven roles that have to be consulted under the governance plan. It could plausibly be double this. |
| Other | 2500 | 2500 | 2600 |  | ESTIMATE. Contingency at roughly 4 percent of the yearly total. Not allocated to any activity. |
| TOTAL |  |  |  |  |  |
| THE CASE FOR THE MONEY |  |  |  |  |  |
| Items curated per year | 8 | items |  |  | ESTIMATE. One item = one curated dataset release. Records are not the unit of work here: a 500-row and a 32,000-row dataset take comparable effort, because the work is licensing, documentation and quality review, not per-row handling. Eight releases in year one, four per year after. |
| Cost per item, year 1 |  |  |  |  |  |
| Hours saved per week for the team | 2.9 | hours |  |  | ESTIMATE, UNVERIFIED. Faculty dataset preparation across five courses, two terms, 15 hours per course per term = 150 hours a year = 2.9 per week. The five-course figure is a SCOPE CHOICE, not a count: I included the ITAI courses whose catalog descriptions involve working with data and excluded the hardware and robotics courses. The per-student figure quoted in the brief additionally assumes three sections per course per year at 25 students, giving about 375 enrollments a year. I have NOT checked the section count or the seat capacity against the HCC class schedule, where both are countable. HCC Institutional Research publishes Fast Facts and a Fact Book, but neither goes below institution level, so they cannot answer it. |
| Value of one hour saved | 55 | dollars |  |  | ESTIMATE. Loaded hourly cost of community college faculty time. |
| Annual value of hours saved |  |  |  |  | FINDING: this is about 13 percent of the year one cost. The hours-saved case does NOT cover this program. The largest benefit is student time, which appears in no budget. See the brief. |
| The yellow cells are filled with an example so you can see the expected format. Replace every one with your own figures and your own assumptions. |  |  |  |  |  |

