# Moderated LMS project report

CS4433 Individual Project | Siyabonga Jamba | 202200995
National University of Lesotho | 2 November 2026

Repository: [Project repository](https://github.com/SebeJamba/ModeratedLMS)

## Abstract

The Moderated LMS is an offline C++17 and SQLite application for assignment submission, marking, departmental moderation and controlled release of results. It connects requirements for fair assessment to enforceable deadlines, role permissions and auditable mark changes. The corrected revision passes 45 recorded test cases on MSVC and GCC, with 79.52% measured application-core line coverage. These results support the tested assessment workflow; outstanding administration, metadata, performance and recovery requirements prevent full operational acceptance. This report summarises the project lifecycle and links to diagrams and detailed evidence.

## 1 Introduction

The project addresses a school environment with older computers and unreliable connectivity. Its purpose is to manage assessment locally while ensuring that lecturers cannot publish unchecked results and students receive consistent deadlines and feedback. The four roles are Administrator, Lecturer, Head of Department and Student. SQLite provides persistent local records without requiring a database server. The lifecycle structure follows the supplied assignment and software engineering guidance on requirements, design, testing and evolution (Sommerville, 2022).

## 2 Project management plan

The seven-week plan moves from feasibility in week 1 through requirements in weeks 1–2 and design in weeks 2–3. Implementation occupies weeks 4–5, verification weeks 5–6, deployment documentation week 6, and maintenance and viva preparation week 7. The [Gantt chart](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/01_gantt_chart.png) records the schedule. As an individual project, analysis, development, testing and release responsibilities belong to one student; planned reviews do not constitute independent approval.

The feasibility proposal assumes existing computers and free tools, giving estimated new hardware and software purchase costs of M0.00. Training, support and recovery costs are not measured. Scope excludes payments, video lessons, plagiarism detection and a web portal. This protects time for assessment integrity and moderation. The 800-student population and two-second login response remain performance targets requiring measurement.

The main original risks are scope creep, rejected design, SQLite resource errors, individual workload and hardware failure. Controls include requirement traceability, early tests, managed resource ownership, transactions, frequent commits and backups. Progress should be assessed through demonstrated outcomes rather than completed activities. The [Updated risk register](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/evidence/updated-risk-register.csv) retains the original exposures and current mitigation status.

## 3 Requirements engineering

Stakeholder priorities shape the workflow. School management and the HoD require checked results; lecturers need marking and extension controls; students need resubmission and written feedback; the IT officer needs secure offline storage. The agreed lifecycle is SUBMITTED → MARKED → MODERATED → RELEASED. Moderation and publication are separate decisions. Students must not see marks or feedback before release. The [Use case diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/02_use_case.png) shows the actors and intended interactions.

The functional baseline covers four-role authentication, user and department administration, course allocation, assignment creation, individual extensions, submission tracking, resubmission, late penalties, marking with feedback, departmental moderation, separate release and permanent mark-change auditing. Class-wide extensions form the maintenance enhancement. The nonfunctional baseline requires salted password hashing, parameterized SQL, offline operation, graceful error handling, at least 70% business-logic line coverage and the stated login performance target.

Observable acceptance conditions include rejecting an unenrolled student, preventing an unrelated lecturer from extending an assignment and blocking an HoD from another department. A successful submission stores one active attempt. Replacement is permitted strictly before the effective deadline while the attempt remains unmarked and eligible. Initial submission exactly at the deadline is on time. A first late attempt can be recorded, with the penalty applied when marked.

The implemented penalty deducts 10% of available marks for each started 24-hour late period through 72 hours, with zero awarded beyond that limit. The effective deadline is the latest applicable base, class or individual date. Tests encode these interpretations, but school approval of rounding and deadline equality is still needed. Full administration and assignment descriptions remain incomplete. [Functional requirement traceability](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/evidence/requirement-traceability.csv) and [Additional nonfunctional traceability](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/evidence/nonfunctional-traceability.csv) identify evidence and gaps.

## 4 Software design document

The design separates presentation, business rules and persistence. User is the shared role abstraction; Assignment, Submission, Extension and AuditLog represent academic records. Repository interfaces are intended to isolate storage, while an interchangeable penalty Strategy isolates the calculation. The [Component diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/03_component.png) and [Class diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/03_class.png) describe the proposed structure. Complete submission-repository separation remains a design gap in the executable implementation.

The database relates users, departments, courses, enrolments, assignments, submissions, extensions and audit entries. Foreign keys support referential integrity; transactions keep related changes atomic. The [ER diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/03_erd.png) describes the baseline relationships. The corrected executable schema and migrations govern actual data behaviour where they differ from the original illustration. Behaviour is documented through the [Activity diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/03_activity.png), [Submission sequence diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/03_submission_sequence.png) and [Moderation sequence diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/03_moderation_sequence.png); the [Required state machine](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/08_07_Required_State_Machine.png) records the corrected lifecycle.

## 5 Implementation

The application uses C++17, SQLite and a console interface. CMake builds the application, core library and Catch2 tests. AssessmentService centralises submission eligibility, effective deadlines, penalties, marking, feedback and release rules. DeadlineRepository handles class and individual overrides. This reduces disagreement between displayed deadlines and the dates used for assessment decisions, although remaining legacy menu and repository responsibilities need further refactoring.

Submission decisions use application time and verified enrolment. Replacement retires the previous active attempt rather than leaving competing active records. Marks must be finite and within the assignment maximum. Lecturer marking creates MARKED work; authorised departmental moderation produces MODERATED work; a separate release action publishes it. Regrading returns the result to MARKED and hides it until reviewed and released again. A stored work path identifies a file; the program does not upload, copy or validate its contents.

Password corrections use Windows BCrypt PBKDF2 with 600,000 iterations, random 16-byte salts and 32-byte derived keys. Legacy credentials are upgraded on successful login. Parameterized SQL protects variable values. Mark changes and linked audit entries commit together, recording actor, submission, time, old and new values and a reason. An audit-write failure rolls back the grade change. These safeguards do not protect a database copied through unrestricted operating-system access.

## 6 Verification and validation

The strategy connects requirements to acceptance checks, architecture to integration tests and business rules to unit tests. Boundary analysis and equivalence partitions address deadlines, invalid marks, role permissions and missing records, following ISTQB (2024). Deadline cases include on-time equality, partial late days, the 72-hour boundary and expired replacement eligibility. The [Penalty boundary examples](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/evidence/penalty-boundaries.csv) explain representative expected outcomes.

Historical v1.0 and v1.1 snapshots preserve ten failing conformance checks. Corrective revision 97a24be passes all 45 recorded cases on both MSVC and GCC; both CTest groups pass. This includes regression checks for effective deadlines, one active attempt, publication visibility, departmental authority, audit rollback and class extensions. The [Full recorded test results](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/evidence/full-test-results.csv) provide case-by-case outcomes. These recorded results describe the corrected revision, not the earlier snapshots.

Measured application-core coverage is 602 of 757 executable lines, or 79.52%, exceeding the specified 70% threshold for that measurement scope. AssessmentService coverage is 94.69%. Coverage shows executed lines, not proof that every requirement is correct. Selected clang-tidy checks reported no findings across six files. Login timing with 800 stored students, representative user acceptance and target-machine recovery remain unexecuted acceptance activities; they must not be represented as passed tests.

## 7 Configuration management and quality assurance

Git records the baseline, enhancement and corrections in the existing project repository. The v1.0 and v1.1 tags identify review snapshots, including their known defects; the later correction identifies improved behaviour. Version labels alone do not establish an accepted release. Changes should state the affected requirement, implementation, migration, regression evidence and remaining limitation so that a reviewer can reproduce the result.

GitHub Actions automates Windows builds and tests with MSVC and GCC coverage. The checks should run against the revision proposed for merging, and failed checks should be investigated rather than bypassed. The repository retains source, tests, build configuration, diagrams and measured evidence. Generated build directories, credentials and operational student databases should be excluded. Quality review combines automated checks with traceability, policy review and explicit unresolved requirements.

## 8 Deployment

Deployment is intended for a Windows workstation using a dedicated application directory and local lms.db. The [Deployment diagram](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/07_deployment.png) describes the arrangement. Build from the repository root using CMake, build the selected configuration and run the full CTest suite before selecting the executable. Start it from the intended working directory so that the database is created or opened in the expected location. Synthetic accounts and records should be used for demonstration.

A deployment rehearsal should create a course, enrol a student, set an assignment, submit work, mark with feedback, moderate and release. Check that the student cannot see feedback before release and can see it afterwards. Verify extensions from the student account and confirm that subsequent assessment uses the same date. Default demonstration credentials and remaining legacy accounts require review before real use.

Before upgrading, close the application and preserve the database, referenced work and matching executable. Test migration on a copy, inspect old course mappings and date-only deadlines, then rehearse restoration in a separate directory. Retain a failed copy for diagnosis. School-machine installation, successful restoration and operational approval remain outstanding; a written procedure is not evidence that recovery has succeeded.

## 9 Maintenance through change request CR1

CR1 allows the allocated lecturer to extend an assignment for a whole class. The implementation validates a later timestamp and updates a durable class override together with current student overrides in one transaction. A longer individual accommodation is preserved. Later enrolments inherit the class decision, avoiding inconsistent treatment between existing and newly enrolled students.

The change affects submission eligibility, replacement, penalties, student deadline display and enrolment as well as the lecturer menu. Regression tests cover unauthorised actors, invalid dates, preserved individual dates, later enrolment and transaction rollback. The [Maintenance impact mapping](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/evidence/maintenance-impact.csv) and [CR1 class addendum](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/images/08_02_CR1_Class_Addendum.png) explain the affected artefacts. Maintenance closure still requires policy approval, reviewed legacy mappings and the unfinished original acceptance work.

## 10 Professional legal and ethical issues

Assessment records affect learners, so fairness, privacy and truthful evidence are central responsibilities (ACM, 2018). Students should access only their own results after authorised release. Staff permissions should follow course and departmental responsibility, and class changes must preserve longer individual accommodations. Clear prompts and representative usability checks are needed before claiming that the console interface meets user needs.

Public demonstrations and test evidence should use synthetic records. Real marks, credentials, private work and operational databases belong outside the public repository. Workstation and backup permissions are necessary because application roles cannot secure a copied database. The school must confirm applicable privacy, retention and record-management obligations; no completed legal review or institutional approval is claimed.

Reporting should distinguish original defects, corrected tests and planned checks. Third-party software and methodological sources require accurate credit. External assistance must be handled according to confirmed course rules and the contribution actually made. Referencing a tool does not establish permission for another form of assistance. The author remains responsible for reviewing the submission and explaining its code and decisions.

## 11 Conclusion

The project demonstrates a coherent offline assessment workflow with controlled publication, consistent deadlines and transactional audit records. The corrected revision has reproducible passing regression evidence and measured coverage above the stated threshold. Full administration, assignment descriptions, repository separation, legacy-input hardening, performance measurement and deployment recovery remain open. The appropriate current outcome is a controlled demonstration candidate; operational use requires those gaps and school acceptance to be resolved.

## 12 References

Sommerville, I. (2022). Software Engineering, 10th ed., Pearson eText. Pearson. Lifecycle, requirements, design, testing and quality guidance. [Publisher and contents](https://www.pearson.com/en-us/subject-catalog/p/learning-theories-an-educational-perspective/P200000003258/9780137503148).

ISTQB (2024). Certified Tester Foundation Level Syllabus v4.0.1. Test levels, boundary analysis and test management. [Official syllabus and downloads](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/).

ACM (2018). ACM Code of Ethics and Professional Conduct. [ACM Code of Ethics](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-and-professional-conduct.pdf).

Canva (n.d.). Graph maker and diagrams. [Canva diagram tool](https://www.canva.com/graphs/). PlantText (n.d.). Online PlantUML editor. [PlantText tool](https://blog.planttext.com/about/). GanttProject (n.d.). Scheduling application. [GanttProject tool](https://www.ganttproject.biz/). PlantUML (n.d.). Diagram language and documentation. [PlantUML documentation](https://plantuml.com/). Tool references do not establish the origin of every baseline image.

National University of Lesotho (2026). CS4433 Final Project Individual Assignment. Jamba, S. (2026). Supplied phase reports and project repository, corrected revision 97a24be. [Corrected requirement report](https://github.com/SebeJamba/ModeratedLMS/blob/main/assessment-documents/06_Fixed_Requirements.md).

## 13 Supporting appendices

The linked evidence provides traceability, full test outcomes and the updated risk register. Role instructions and safeguards are supported by [Role safeguards](https://github.com/SebeJamba/ModeratedLMS/blob/main/Project-Report/evidence/role-safeguards.csv). All diagrams remain separate image hyperlinks in the repository; no diagrams or tables are embedded in this report.