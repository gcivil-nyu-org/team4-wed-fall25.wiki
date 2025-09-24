## Sprint Goal
Collaborate as a team and produce project requirements : high-level context diagram, main user personas, a list of epics and user stories for 1 epic

## High-Level Context Diagram – Note2Web

<img width="600" height="600" alt="Untitled diagram _ Mermaid Chart-2025-09-23-014638" src="https://github.com/user-attachments/assets/954c2a73-2a7d-4120-8d7e-ac1ab40b1612" />

***

## Main User Personas

### Data Scientist / ML Engineer (Uploader)
Trains and experiments in Google Colab, then exports a reproducible bundle (model.pt + predict.py, optional .ipynb). Their primary goal is to get a working model into a lightweight, CPU-only web environment without wrestling with infra. They care about fast feedback on whether the model loads, the predict(input) contract is correct, and that each upload becomes a traceable version they can activate or roll back.

### Reviewer (Non-technical Team Member)
Uses a simple web form to try the active model with realistic inputs and quickly judge whether outputs make sense. Reviewers don’t touch notebooks or code. They need clear instructions on input format, human readable results, and the ability to leave focused feedback tied to a specific run or version. Their success is being able to validate behavior and communicate issues or approval to the model owner.

### Administrator
Oversees the system’s integrity and access. Admins manage accounts and roles, monitor validation logs and failures, and maintain an audit trail for uploads, activations, and rollbacks. They prioritize safety (timeouts, CPU-only), reproducibility, and moderation of feedback so the demo environment stays reliable for class use and Testing Party events.

***

## Epics

### 1. Model Upload & Validation
Users upload a trained model (model.pt) with its inference entrypoint (predict.py). The app performs a one-time CPU-only validation (load + dummy inference), then produces a pass/fail report.

* As a Data Scientist, I want to view the validation report so that I can fix issues before deployment.

* As an Admin, I want to receive an alert when validation fails so that I can monitor system health.

* As a Data Scientist, I want to quickly re-upload a fixed model after validation failure so that I don’t repeat all steps from scratch.

* As a Data Scientist, I want my successful upload to be marked as a new version so that I can later promote or roll back.

* As a Data Scientist, I want to upload model.pt and predict.py together so that my model can be validated.

* As a Data Scientist, I want the system to auto-validate my upload so that I know it works before activation.

* As an Admin, I want to confirm predict.py exposes predict(input) so that the app can serve models consistently.

### 2. Versioning & Rollback

Every validated upload becomes a version. Users can set the active version, compare versions, and roll back if needed.
* As a Data Scientist, I want a new version created on successful validation so that every change is tracked.

* As a Data Scientist, I want to view a list of versions with timestamps and notes so that I can see history.

* As a Data Scientist, I want to set the active version so that the app serves the intended model.

* As an Admin, I want to roll back to a previous version so that I can quickly recover from issues.

* As a Data Scientist, I want to add a short note/tag to each version so that teammates understand changes.

* As an Admin, I want an audit entry whenever a version is activated or rolled back so that changes are traceable.

* As an Admin, I want to restrict deletion of versions that are in use so that we don’t break running demos.

### 3. Prediction via Web Form
A simple UI where Reviewers can submit an input, call predict(input) on the active version, and see results.
* As a Reviewer, I want to submit inputs (text/file) so that I can get predictions from the active model.

* As a Reviewer, I want to see the model’s output clearly formatted so that I can interpret results.

* As a Reviewer, I want to see basic latency/runtime so that I understand performance.

* As a Reviewer, I want helpful error messages if inference fails so that I can correct my input.

* As a Reviewer, I want sensible input validation and size limits so that the form is reliable.

* As a Reviewer, I want to download/save the prediction output so that I can share it with my team.

* As a Data Scientist, I want the form to call the active version automatically so that results reflect the current model.

### 4. Feedback & Comments
Reviewers attach comments to prediction runs or versions; Data Scientists can read/respond.
* As a Reviewer, I want to leave a comment on a prediction result so that I can give qualitative feedback.

* As a Data Scientist, I want to be notified when my model receives a new comment so that I can respond quickly.

* As a Data Scientist, I want to link a comment to a specific version so that feedback is contextual.

* As a Reviewer, I want to edit or delete my own comments so that I can correct mistakes.

### 5. Authentication & Roles
Basic account system with role-based access for Data Scientists, Reviewers, and Admins.
* As a User, I want to sign up and verify my email so that I can access the app securely.

* As a User, I want to log in and log out so that I can use the app safely.

* As a User, I want to reset my password via email so that I can regain access if I forget it.

* As an Admin, I want to assign roles (Data Scientist, Reviewer, Admin) so that access is controlled.

* As a User, I want my access to be restricted by role so that I only see the features I need.

* As a User, I want to update my profile (name, org) so that my account is accurate.

### 6. Admin & Audit
Administrative views for user management, validation logs, and an audit trail.
* As an Admin, I want to see a list of users and their roles so that I can manage access.

* As an Admin, I want to upgrade/downgrade roles so that permissions match team responsibilities.

* As an Admin, I want to suspend or re-enable a user so that I can control access when needed.

* As an Admin, I want to view validation logs and recent failures so that I can monitor reliability.

* As an Admin, I want an audit trail of uploads, activations, and rollbacks so that changes are traceable.

* As an Admin, I want to export logs (CSV/JSON) so that I can share them during reviews or demos.