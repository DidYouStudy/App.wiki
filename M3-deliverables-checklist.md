# M3 Team Checklist

Use this page to track the team's M3 deliverables and the team-level grading criteria. It intentionally excludes individual grading criteria. Checkboxes are for tracking progress; completing them does not guarantee a particular grade or belt.

# First Deadline

- [ ] Submit the team deliverables by **Friday, December 11 at 08:45**.

## Required Team Deliverables

### Design and documentation

- [ ] Update the Figma and architecture diagram so they drive development.
    - [ ] Have the final version of the mockups on Figma
    - [ ] Have the final version of the architecture diagram on Figma
- [ ] Name the Figma file **M3** and link it from the project GitHub repository.
    - [ ] Create the time stamp on Figma named **M3**
    - [ ] Link it to the Wiki
    - [ ] Provide the image for the architecture diagram on the Wiki
- [ ] Provide an up-to-date README with an app overview, architecture and key components, setup instructions, and contribution guidelines.
- [ ] Provide an `AGENTS.md` describing coding standards, architectural conventions, and build and test commands.
    - [ ] Merge PR #289 into main
- [x] Document the information a new human or AI contributor needs to contribute effectively, including hard-to-understand code, unusual design decisions, team conventions, workflows, processes, and standards.

### Code quality and testing

- [ ] Set up a fully functional CI pipeline and Sonar integration.
    - [ ] Update the flacky emulator test on the filterRadius
- [ ] Ensure the code is analyzed by Sonar and has no remaining quality issues.
    - [ ] Resolve the one issue on SonarCloud
- [ ] Provide high-quality tests, including at least **4 meaningful end-to-end tests** across M1, M2, and M3.
    - [ ] Merge PR #543 into main

### Release and app implementation

- [ ] Generate a high-quality APK through CI and publish it in Releases.
    - [ ] Ensure the final checks on main are green
    - [ ] Have an **M3** release tag with the stable APK
- [x] Ensure the APK is ready to run on an Android smartphone and features at least **2 meaningful epics**.
- [x] Fully implement offline mode.
- [x] Support multiple users and authentication.
- [x] Use at least **1 public cloud service in addition to authentication**.
- [x] Use at least **1 phone sensor meaningfully** (for example, GPS, accelerometer, camera, or microphone).

### Personalized criteria for our team

- [ ] Eliminate the exclamation points from Figma by correcting the UI in our app
- [ ] Close all currently opened issues on the Scrum Board
- [ ] Close all currenlty opened PRs

## Team Grade and Belt Criteria

The team grade is based on **Completeness (20%)**, **Functionality (20%)**, **Maintainability & testing (20%)**, **User experience (15%)**, **Autonomy & demo quality (15%)**, and **Documentation (10%)**.

The belt checklists below are cumulative: each higher belt includes the requirements of the previous belt in that category. The overall team belt also depends on the category-level belts meeting the overall rules below.

### Overall team belt rules

- [ ] **Yellow overall:** Earn Yellow or higher in all but one category; the category below Yellow must be one that has no Yellow minimum.
- [ ] **Green overall:** Earn Green or higher in all but one category; that exception must be a category whose Green-level requirement is Yellow or higher. Earn at least Yellow in the remaining category.
- [ ] **Blue overall:** Earn Blue or higher in all but one category; that exception must be a category whose Blue-level requirement is Green or higher. Earn at least Green in the remaining category.
- [ ] **Black overall:** Earn Black in every category.

### Completeness

- [x] **Yellow:** Implement 2 meaningful epics; make offline mode work; make authentication and user interactions work; use a public cloud service besides authentication; use at least one phone sensor meaningfully.
- [x] **Green:** Complete both epics fully; develop advanced and original features in depth; make the app fully usable offline and sync on reconnect.
- [ ] **Blue:** Make a sensor central to an epic; provide advanced offline mode, keeping shared data consistent when users edit it offline, with predictable conflict resolution and visible sync status.
- [ ] **Black:** Polish the epics to a level beyond expectations.

### Functionality

- [ ] **Yellow:** Avoid crashes; store and retrieve data across devices; make the main user flows work end-to-end without major bugs.
    - [ ] Test the final APK for bugs and crashes
- [ ] **Green:** Make the main user flows work without bugs.
- [ ] **Blue:** Handle incorrect input from clueless users with clear feedback; withstand malicious users without crashes, bugs, or information disclosure.
- [ ] **Black:** Work reliably under stress and malicious inputs, and behave coherently and predictably throughout.

### Maintainability & testing

- [ ] **Yellow:** Keep the code architecture clean and documented; keep CI green on `main`; reach at least **95% line coverage**; pass the Sonar quality gate; provide at least **4 meaningful end-to-end tests**; use consistent code conventions.
    - [ ] Make sure the final merge is green on main
    - [ ] Resolve the one issue on SonarCloud
- [ ] **Green:** Use modular code, concise single-purpose functions, and descriptive names; keep the overall design clean and simple so changes are easy to implement.
- [ ] **Blue:** Cover both epics with end-to-end tests; make the code and test structures well thought-out and elegant; remove redundant code so every line is useful and necessary.
- [ ] **Black:** Provide exemplary test quality, a professional-level code architecture, and a design that stands out.

### User experience

- [ ] **Yellow:** Match the UI to the M3 Figma, keep it visually consistent, and make it usable by a first-time user.
    - [ ] Remove the final exclamation marks
- [ ] **Green:** Let a first-time user complete the main flow easily without help; always provide clear feedback.
- [ ] **Blue:** Provide polished, streamlined interactions and intuitive, well-thought-out features; make it intuitive to move between flows and navigate back.
- [ ] **Black:** Deliver a release-quality app ready for real users.

### Autonomy & demo quality

- [ ] **Yellow:** Integrate coaches' feedback without needing the same feedback repeated from Sprint to Sprint; run Scrum events as a team; prepare a demo of the Increment every week; need coach intervention only occasionally.
- [ ] **Green:** Give a well-thought-out, succinct demo with a compelling problem statement; need coach intervention only rarely; raise and solve most blockers as a team.
- [ ] **Blue:** Give compelling demos that make users want to use the app; always raise and solve blockers as a team; operate autonomously with almost no coach intervention.
- [ ] **Black:** Need no coach intervention and deliver a BOTA-quality demo every Sprint.

### Documentation

- [ ] **Yellow:** Maintain a high-quality README and `AGENTS.md`; keep the M3 Figma and architecture diagram up to date and linked from the repository.
    - [ ] Update README
    - [ ] Merge PR #289 for the `AGENTS.md` file
- [ ] **Green:** Clearly document repository structure and code architecture; use the Figma and architecture diagram to drive development; employ agentic software-development pipelines.
- [ ] **Blue:** Explain the hard parts, team conventions, and processes in the wiki; document clear contribution and development workflows; maintain a solid, well-documented agentic pipeline.
- [ ] **Black:** Enable a new human or AI contributor to contribute without asking anyone; provide an advanced, sophisticated, excellently documented agentic pipeline.

# Second Deadline

- [ ] Submit the team deliverables by **Friday, December 18 at 23:59**.

## Required Deliverables

- [ ] Complete survey
