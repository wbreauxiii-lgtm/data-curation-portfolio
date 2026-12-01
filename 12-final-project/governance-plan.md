# Willie Breaux

ITAI 3375, Lab 12: Governance and Compliance Plan

Author: Willie Breaux Collaborator: Claude (Anthropic)

6 November 2026


## 1. The project, the data, and the people in it

**The project:** a university AI program operates a curated benchmark repository. It holds, documents and distributes datasets to students, faculty and external researchers for teaching and for validating machine learning systems. The dataset in scope is Adult Census Income, approved for distribution with stated limits following the asset assessment and quality audit I conducted earlier.

**What the program does and does not do:** it makes no decision about any individual. It holds data, describes it, and controls who may obtain it. That distinction determines most of what follows: the program's obligations are about accuracy of description and control of access, not about automated decisions.

**Why it still carries decision risk:** the benchmark is distributed to be used validating fairness claims for systems that decide hiring, credit and housing. The program's description of what the data can support propagates into those systems. The curator is usually the first person in a position to see this.


### What is actually held

| Data category | What it contains                                                                                                                                                 | People in it                                                                             | Volume                                                |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| The benchmark     | 1994 CPS extract: age, workclass, education, marital status, occupation, relationship, race, sex, capital gain and loss, hours per week, native country, income band | ~32,561 US residents surveyed in 1994, now aged roughly 50 to 99 or deceased                 | 32,561 records, 15 fields                                 |
| Access logs       | Account identifier, timestamp, dataset and version retrieved, IP address, purpose statement                                                                          | Enrolled students, faculty, and external researchers. Includes dual-credit students under 18 | One row per retrieval, retained per schedule in section 5 |
| Derived artifacts | Audit findings, synthetic extensions, model evaluation results produced by students and staff                                                                        | No direct subjects, but inherit the benchmark's subjects                                     | Variable                                                  |

**Known defects, carried forward from prior work and material to every section below:** 33.1 percent female against roughly 51 percent of the 1994 population, caused by the HRSWK\>0 extraction filter rather than by sampling. Missing values stored as the string "?", 4,262 of them, which standard profiling reports as zero. Missing occupation at 7.8 percent for women against 4.6 percent for men, and above the White rate for every non-White group. Amer-Indian-Eskimo at 311 records and Other at 271. Top-coded values at age 90, hours 99, and capital gain 99,999. No identifier column, so no record can be traced to its source.


## 2. Regulatory mapping

Mapped by reasoning from what is in this data and who these people are rather than from a list of statute names.

| Question          | What I established                                                                                                                                                                                                                                                                                                                                                             | What it triggers                                                                                                                                 | Confidence                                                                 |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| What is in it         | It identifies people in combination. Age, sex, race, native country, education and occupation together form a quasi-identifier. Two groups hold only 311 and 271 records, so rare value combinations are near-unique. The Census Bureau top-coded age at 90 and capital gain at 99,999, which is direct evidence that the originating agency judged re-identification a live risk. | Privacy law applies to the benchmark despite its public and CC0 status. Removing names is not the same as anonymity.                                 | High. Based on field inspection and the presence of disclosure controls.       |
| Who are the people    | US residents surveyed in 1994 under Title 13 confidentiality. No consent was obtained for machine learning use, which did not exist as a use at collection. Separately, access log subjects are current students, a population that includes dual-credit students under 18.                                                                                                        | Texas comprehensive privacy law for log subjects. Heightened obligations for minors. Title 13 question for the benchmark, unresolved, see section 6. | Mixed. High for log subjects. The Title 13 reach is the central open question. |
| What sector is it     | Two overlapping sectors. The benchmark is federal statistical data. The access logs are education records held by an educational institution.                                                                                                                                                                                                                                      | Sector-specific obligations attach to the logs that do not attach to the benchmark. The two categories cannot be governed under one policy.          | High.                                                                          |
| What decisions follow | None directly. The program makes no decisions about any individual. But the benchmark is distributed to be used validating fairness claims for systems that decide hiring, credit, and housing.                                                                                                                                                                                    | Automated-decision and transparency expectations reach the program indirectly, through what it tells recipients the benchmark can support.           | Medium. The obligation is real but its legal weight is untested.               |


### Which of the four categories apply

**Sector-specific:** yes, to the access logs. They are education records held by an educational institution, which carries obligations that follow the record regardless of where it is stored. Not to the benchmark, which is federal statistical data rather than health, education or financial records.

**State comprehensive privacy:** yes, to the access logs, whose subjects are current Texas residents with rights to see, correct and delete. Arguably to the benchmark, since de-identified records that can be re-identified in combination are still personal information under most frameworks. The program treats it as in scope rather than relying on the public and CC0 status as a defense.

**International frameworks:** possible and unresolved. These apply based on whose data it is rather than where the organization sits. Any enrolled international student generating access log rows brings their home jurisdiction's rules into scope. The program does not currently record student nationality against log rows and therefore cannot establish whether this applies. Recorded as a gap in section 6.

**AI-specific:** indirectly. The program operates no automated decision system. The obligation that reaches it is transparency about what the benchmark can and cannot support, which is a description obligation rather than a decision obligation.


### The five things almost every framework requires, applied here

**A lawful reason to hold it:** benchmark, CC0 dedication plus the public-domain status of US government works. Logs, operational necessity for access control and audit. Both recorded.

**Only what you need:** the access log currently records IP address. No control or audit purpose requires it, and it is a direct identifier. Recommendation in section 6 is to stop collecting it.

**Rights for the individual:** can be honored for log subjects, who can be identified and contacted. Cannot be honored for benchmark subjects. There is no identifier column, so no 1994 respondent could locate their own record even if they asked. The de-identification that protects them removes any mechanism for them to exercise a right. Stated rather than papered over.

**Security appropriate to sensitivity:** section 4.

**Records that prove it:** the audit checkpoints in section 4, plus the stated-limits document required before any release.


## 3. Roles and decision rights

Every entry below is a role, not a team and not a person. Assigning responsibility to a team instead of a role fails for an operational reason: during an incident, a team is nobody.

| Role                      | Decides alone                                                                                                                        | Must escalate                                                                                              | Holds veto over                                              |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Data Curator                  | What enters the collection, how it is described, what the stated limits are, when a defect notice is issued to past recipients           | Any newly identified re-identification pathway. Any request to remove a documented limitation from the record. | Release of any dataset whose stated limits have not been written |
| Program Director              | Approval to publish or withdraw a dataset. Acceptance of residual risk after assessment. Who is accountable for each dataset.            | Any incident involving log data. Any request from outside counsel or a regulator.                              | Any release, including one the Curator approved                  |
| Institutional Privacy Officer | Whether a re-identification assessment is required and whether its result is acceptable. Classification of a dataset's sensitivity tier. | Novel questions of statutory reach, including the Title 13 question in section 6.                              | Release of any dataset classed above the lowest sensitivity tier |
| IT Security Lead              | Access control configuration, encryption standards, log retention mechanics, who holds standing access.                                  | Any access anomaly. Any confirmed unauthorized retrieval.                                                      | Continued operation of any system failing an access review       |
| Registrar                     | Whether a disclosure of access log data is permitted, and under which exception.                                                         | Any request involving a student under 18 where guardian authority is unclear.                                  | Any disclosure of access log data to a third party               |
| IRB Chair                     | Whether a proposed research use of the benchmark requires review.                                                                        | Questions of consent reach for the original 1994 subjects.                                                     | Research use lacking required review                             |
| General Counsel               | Interpretation of statutory obligation. External notification wording.                                                                   | n/a. This is the escalation endpoint.                                                                          | Any external communication about an incident                     |

**The rule that makes this work:** every dataset has exactly one named accountable role recorded against it, which is the Program Director. Shared accountability is the condition under which nothing gets decided at 2am.

**Separation deliberately built in:** the Data Curator can block a release but cannot authorize one, and the Program Director can authorize but cannot write the limits document. Neither can ship a dataset alone. That is intentional friction at the point where the program's description of the data becomes a claim others rely on.

**What is explicitly not delegated:** external communication during an incident. General Counsel alone.


## 4. Audit checkpoints across the lifecycle

Five lifecycle stages. Governance applied only at release is theatre, so four of the five sit before or after it.

| Lifecycle stage | Checkpoint                                                                                                                                                 | Frequency                            | Owner and trigger to act                                                                                                                                                                                  |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Before ingest       | Confirm permission and record its basis. Classify sensitivity. Run a quasi-identifier scan: list every field combination with a group smaller than 50 records. | Every dataset, once, before acceptance   | Data Curator. Any combination below 50 records routes to Privacy Officer before acceptance.                                                                                                                   |
| During processing   | Record every transformation. Re-run group counts after any filtering step and compare to pre-filter counts by group.                                           | Every processing run                     | Data Curator. Any group losing more than 1.5x the median removal rate halts the run. This checkpoint exists because an earlier analysis of this benchmark found dropna() removes Other at 2.18x White's rate. |
| At release          | Verify the stated limits document exists, is dated, and names what the dataset is not suitable for. Verify access tier matches classification.                 | Every release and every version          | Program Director. No limits document, no release. Curator holds veto.                                                                                                                                         |
| In use              | Review access logs for retrievals inconsistent with the stated purpose. Review standing access against current role.                                           | Logs monthly. Standing access quarterly. | IT Security Lead. Any account with access exceeding its current role is revoked within 5 business days.                                                                                                       |
| End of life         | Apply the retention schedule. Confirm destruction or continued justification in writing.                                                                       | Annually                                 | Program Director. Any dataset past schedule without written justification is withdrawn from distribution.                                                                                                     |


### Security controls these checkpoints depend on

**Access control:** role-based, with the quarterly review in the "in use" row above as the enforcing mechanism. Most incidents involve legitimate accounts holding more access than the job required, which makes the boring quarterly review the single highest-value control here.

**Encryption:** at rest and in transit for access logs, which contain identifiers. The benchmark is public and CC0, so encrypting it protects nothing and the plan does not pretend otherwise.

**Audit trails:** retrieval logging is what makes both the "in use" checkpoint and any later investigation possible. Without it the incident procedure in section 5 cannot complete its ASSESS phase.


### Privacy techniques considered

| Technique          | Why it is or is not used here                                                                                                                                                                                                               | The honest tradeoff                                                                                                                                                                               |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| De-identification      | Already applied at source. The file carries no names, no identifiers, no record numbers. This is also its weakness: it is the only protection present.                                                                                          | Weaker than it appears. Combination re-identification is still possible. Age plus sex plus race plus occupation can single out individuals in groups of 311.                                          |
| Differential privacy   | Not applied, and not proposed. The benchmark's value as a teaching artifact depends on students seeing the real defects in it. Adding noise would mask exactly what it is used to teach.                                                        | Rejected deliberately, which is a governance decision and is recorded as one.                                                                                                                         |
| Federated approaches   | Not applicable. The data is already published and distributed. There is nothing to keep in place.                                                                                                                                               | n/a                                                                                                                                                                                                   |
| Synthetic substitution | Tested and rejected. A synthetic augmentation trial on this benchmark generated 5,427 records to fill the thin-group gap. Per-group recall on real held-out data changed by 0.0000 for both target groups, and overall recall fell 2.85 points. | Synthetic substitution helps only if the generator does not memorize. Memorisation was tested and was not the problem. The problem was that 190 real people cannot support 2,187 rows of information. |


## 5. Incident response procedure

*One page by design. A procedure too long to read under pressure does not get read under pressure.*


### What counts as an incident

**Type A, exposure:** unauthorized retrieval of access log data, credential compromise, or any disclosure of log data without a recorded basis.

**Type B, defect:** discovery that a distributed dataset carries a material defect not stated in its limits document, where recipients may have relied on it.

Both run the same four phases. Type B has no external regulatory clock but does have a disclosure obligation to past recipients, owned by the Data Curator.

| Phase | Clock                | Who acts                                                                                     | Action                                                                                                                                                                                                |
|-----------|--------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CONTAIN   | 0 to 1 hour              | IT Security Lead, alone, no approval needed                                                      | Revoke the implicated credential. Suspend the affected dataset from distribution. Do NOT investigate cause yet. Preserve logs; change nothing else.                                                       |
| ASSESS    | 1 to 24 hours            | Data Curator with IT Security Lead                                                               | Establish: which dataset and version, which records, how many people, which categories (benchmark or log), whether any subject is under 18. Write the count even if approximate, and mark it approximate. |
| NOTIFY    | Within 24 hours internal | Program Director notifies Privacy Officer and General Counsel                                    | Internal notification is not optional and does not wait for a complete assessment. The regulatory clock typically starts when the organization becomes aware, not when it finishes investigating.         |
| NOTIFY    | External, per counsel    | General Counsel decides wording and timing; Registrar co-signs anything touching student records | Assume days, not weeks. Do not send external notice without General Counsel. Do not delay internal escalation waiting for certainty.                                                                      |
| RECORD    | Continuous from minute 0 | Whoever is acting writes it down as they act                                                     | Timestamped log of every action and decision, written during, not after. If it was not written down it did not happen.                                                                                    |


### Three rules that override everything above

**1. Contain before you understand.** Do not investigate root cause while exposure continues. The first hour is for stopping it.

**2. Escalate on suspicion, not on confirmation.** Internal notification within 24 hours is triggered by a credible report, not by a completed investigation. Waiting for certainty is how organizations miss statutory deadlines.

**3. Write it down while it happens.** Reconstructed timelines are disputed timelines.


### Worked example, Type B

A vendor publishes a fairness claim for a hiring tool, validated against this benchmark. The claim rests on per-group performance for Amer-Indian-Eskimo applicants. Program records show 311 records for that group, and the evaluation on file established that a held-out test set for that group carries a margin of roughly plus or minus 17 points, which cannot support the claim made.

CONTAIN: Data Curator suspends distribution of the current version within 1 hour and flags the limits document as under revision. ASSESS: identify every recipient of that version from the access log, count them, within 24 hours. NOTIFY: Program Director informs Privacy Officer and General Counsel within 24 hours; Curator issues a defect notice to every identified recipient naming the specific limit and the specific claim it cannot support. RECORD: throughout.

**Why this is an incident and not a correction:** recipients acted on a description the program provided. The program failed to state adequately what the data is not suitable for before distributing it. That is a governance failure, not a data quality issue.


## 6. What I could not resolve, and what I would escalate

**Whether Title 13 confidentiality reaches this extract.** CPS participation carries statutory confidentiality protections. Whether an extract released for machine learning research in 1996 sits inside or outside those protections is a question I identified during the asset assessment and still cannot answer. Escalate to: General Counsel, with IRB Chair informed. This is the single most consequential open question in this plan, because an adverse answer would affect the lawful basis in section 2.

**Whether international frameworks apply to access logs.** Cannot be established, because the program does not record nationality against log rows. Two options and both have costs: collect nationality, which adds a sensitive field in order to determine whether rules protecting it apply, or apply the strictest standard to all log subjects without establishing need. Escalate to: Privacy Officer and Registrar jointly. My recommendation is the second, because collecting a sensitive attribute to determine whether it is protected is a poor trade.

**Whether CC0 can be relied on at all.** The Kaggle distribution carries a CC0 dedication applied by the uploading account. The Provenance fields on that page are blank. Who applied the dedication and on what authority is not recorded anywhere I could find. The underlying public-domain status of US government works likely makes the point moot, but the plan does not rely on a dedication whose origin is unverified. Escalate to: General Counsel.

**Re-identification risk is assessed but not measured.** Section 2 states that quasi-identifiers exist, based on field inspection and the presence of Census disclosure controls. No formal re-identification attempt was run against auxiliary 1994 data, so the risk is characterized, not quantified. I would not claim it is low. Escalate to: Privacy Officer, to commission an assessment before any expansion of distribution.

**The IP address collection has no owner yet.** Section 2 identifies it as collected without a purpose that requires it. Removing it is a change to a running system and this plan does not have authority to make it. Escalate to: IT Security Lead, with Privacy Officer concurrence.

**Dual-credit minors are identified as in scope but not counted.** The plan states that access log subjects include students under 18 and applies heightened handling to them. I do not know how many there are, and the figure matters because guardian authority requirements scale with it. Escalate to: Registrar.


## 7. Where this plan is compliance and where it is more than compliance

**Compliance is the floor, not the ceiling.**

**Compliance floor:** lawful basis recorded, data minimization reviewed, individual rights honored where mechanically possible, security proportionate to sensitivity, and records that demonstrate all of it. Sections 2 through 5.

**Above the floor, three deliberate choices.** First, the benchmark is treated as in-scope personal information despite its public and CC0 status, because combination re-identification is real and the public status is a weak defense rather than an exemption. Second, the stated-limits document is a release blocker rather than documentation, and the Data Curator holds veto over release without it. Third, Type B defect disclosure is treated as an incident with a notification obligation, which no regulation requires here.

**The honest statement of residual harm.** Every documented defect in this benchmark was present when the program approved it for distribution, and approval was lawful. 1994 data is still being used to validate systems that affect people in 2026. This plan controls who gets it and what they are told. It does not make the underlying artifact suitable for the use it is being put to, and no governance plan can. Lawful is not the same as right.

**What would make me recommend withdrawal rather than governed distribution.** Evidence that a deployed system affecting real people was validated against this benchmark and shipped on the strength of that validation. At that point the program's distribution would be a contributing cause and section 5's Type B procedure would be insufficient.
