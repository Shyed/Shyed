# ABET Assessment Portal

**In progress · Penn State software engineering capstone · Team project**

Faculty preparing an accreditation report need to match assessment results with a grading rubric, student work and feedback. Our portal brings those materials together so a reviewer can follow the evidence behind an assessment.

[Watch the 96-second demo](https://shyed.github.io/sheila-portfolio/abet.html) · [Browse my fork](https://github.com/Shyed/abet-assessment-portal) · [Original team repository](https://github.com/Justin217X/abet-assessment-portal)

[![Faculty dashboard with fictional assignments and deadlines](https://shyed.github.io/sheila-portfolio/images/abet-dashboard.jpg)](https://shyed.github.io/sheila-portfolio/abet.html)

## My contributions

- **React and TypeScript** — I connected dashboards to Django APIs and built the [faculty workflow](https://github.com/Shyed/abet-assessment-portal/commit/21ae76df621cde9b030d0f528cb577e21401234b) for checking the roster, reviewing results and choosing work samples.
- **Python and Django** — I worked on the course, semester and section models, added [assignment versioning](https://github.com/Shyed/abet-assessment-portal/commit/a9ecea2bc037d29f48e5af1fa483b2f640c973ad) and helped prepare data for the dashboards.
- **Scheduling and testing** — I built and tested the [coordinator workflow](https://github.com/Shyed/abet-assessment-portal/commit/df8051a6f69f432189acd1d5405038082ea19520) for saving a schedule and assigning work to faculty.

## A decision behind the interface

A suggested work sample may be a poor example of the skill being assessed. The portal suggests examples using the highest, middle and lowest rubric scores from eligible submissions. Faculty can preview the work and choose a different example before generating the report.

One check on the team prototype replaced the suggested high-scoring example and compared two nine-page PDFs. The selected work and its feedback both changed. The text on the other seven pages stayed the same. That check catches a specific bug where a report could pair one student's work with someone else's feedback.

## Explore the walkthrough

| Start | Role | What to look for |
| --- | --- | --- |
| [0:00](https://shyed.github.io/sheila-portfolio/abet.html#faculty) | Faculty | Confirm the roster, choose evidence and preview the team's combined PDF. |
| [0:49](https://shyed.github.io/sheila-portfolio/abet.html#coordinator) | Coordinator | Save a deadline, assign an assessment and find the update in the activity history. |
| [1:10](https://shyed.github.io/sheila-portfolio/abet.html#evaluator) | Evaluator | Inspect a released sample report in a read-only workspace. |
| [1:21](https://shyed.github.io/sheila-portfolio/abet.html#administrator) | Administrator | Check a mock import, connection status and the event log. |

The recording uses fictional data and a separate demo database. The prototype keeps faculty drafts in the browser tab. The demo does not connect to a live Canvas account, authenticate university users or submit an official assessment. My GitHub fork preserves the team's shared commit history.

[Back to my profile](https://github.com/Shyed) · [More projects](https://shyed.github.io/sheila-portfolio/projects.html)
