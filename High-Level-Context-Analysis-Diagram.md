## Sprint Goal
Collaborate as a team and produce project requirements : high-level context diagram, main user personas, a list of epics and user stories for 1 epic

## High-Level Context Diagram – Note2Web

<img width="600" height="600" alt="Untitled diagram _ Mermaid Chart-2025-09-23-014638" src="https://github.com/user-attachments/assets/954c2a73-2a7d-4120-8d7e-ac1ab40b1612" />

***

## Main User Personas

### Data Scientist / ML Engineer (Uploader)
Trains models in Colab, exports model.pt + predict.py, uploads to the app, manages versions.

### Reviewer (Non-technical Team Member)
Uses the web form to run predictions, reviews outputs, leaves feedback.

### Administrator
Manages authentication, roles, and audits; ensures the system works properly.

***

## Epics

1. Model Upload & Validation – Upload .pt + predict.py (+ optional .ipynb), run CPU validation, produce a report.

2. Versioning & Rollback – Manage versions, set active, rollback, changelog.

3. Prediction via Web Form – Simple UI to run predictions and display outputs.

4. Feedback & Comments – Reviewers add comments/feedback; Data Scientists read/respond.

5. Authentication & Roles – Login/signup, role-based access (uploader, reviewer, admin).

6. Admin & Audit – Logs, user management, audit tools.