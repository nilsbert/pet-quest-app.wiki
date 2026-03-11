# Feature Template

**Epic Reference:** [Link to parent Epic]

**1. Elevator Pitch & Description:**
A concise paragraph explaining what the feature is. It should clearly articulate the high-level functional goal and how it fits into the broader product vision.

**2. Value Hypothesis:**
*If we implement [capability/feature]*  
*Then we expect [specific outcome/metric]*  
*Because [call for rationale based on data or user research]*

**3. Target Audience & Personas:**
- **Primary Persona:** Who is the main user of this feature? (e.g., Vet, Pet Owner)
- **Secondary Persona:** Are there other roles impacted? (e.g., Admins, Customer Support)
- **Market Segment:** (e.g., Enterprise clinics vs. local practices)

**4. Key Capabilities (In-Scope):**
- [ ] List the precise, high-level features that must be built.
- [ ] Keep them bulleted for easy reading.

**5. Out of Scope (Explicitly not doing):**
- [ ] What related ideas are we explicitly choosing to ignore for this iteration?

**6. Success Metrics / KPIs:**
How will we know this feature is successful in production? (e.g., 20% increase in daily active users on the analytics page, 5% reduction in support tickets).

---

# User Story Template

**Title:** [Feature Area] - [Short description]

**Story:**
**As a** [specific Persona]
**I want to** [take a specific action / achieve a capability]
**So that** [I receive a specific value / solve a specific problem]

**1. Context / Background:**
Why is this story being prioritized now? Provide any necessary context that engineers or designers might need to understand the 'why' behind the 'what'.

**2. Acceptance Criteria (BDD Format Preferred):**
- [ ] **Scenario 1:** [Title]
  - **Given** [pre-condition or initial state]
  - **When** [trigger action or event]
  - **Then** [expected outcome or system state change]
  - **And** [additional outcome]

- [ ] **Scenario 2:** [Title]
  - **Given** ...

**3. Dependencies:**
Does this story rely on upstream APIs, design assets, or other team deliverables? List them here.

**4. Non-Functional Requirements (NFRs):**
- **Performance:** (e.g., Page load under 2 seconds)
- **Security:** (e.g., Ensure PII data is masked in logs)
- **Accessibility:** (e.g., Must meet WCAG AA standards)

---

# Bug Defect Template

**Title:** [Component/Page] - [Concise description of the broken behavior] 

**1. Severity & Priority Assessment:**
- **Severity (Impact on system):** [Critical (Crash/Data Loss) / High (Major feature broken, no workaround) / Medium (Feature broken, workaround exists) / Low (Cosmetic/Minor)]
- **Priority (Speed of resolution):** [P0 (Drop everything) / P1 (Next sprint) / P2 (Backlog) / P3 (Someday)]

**2. Environment Details:**
- **OS:** (e.g., iOS 17.1, Windows 11)
- **Device:** (e.g., iPhone 15 Pro, Dell XPS)
- **App Version:** (e.g., v2.4.1 build 402)
- **Browser (if applicable):** (e.g., Chrome 120)
- **Network conditions:** (e.g., 5G, specific VPN)

**3. Pre-requisites:**
What needs to happen *before* the bug can be reproduced? (e.g., "User must have a registered pet older than 5 years", "User must be logged in as an Admin").

**4. Steps to Reproduce (Be painstakingly specific):**
1. Navigate to [URL or Screen]
2. Tap on the [Specific Button name]
3. Enter [Specific test data] into the [Field Name]
4. Trigger the [Action]

**5. Expected Behavior:** 
What *should* the system have done based on the original requirements? Quote acceptance criteria if possible.

**6. Actual Behavior:** 
What *actually* happened? Include full error messages if applicable.

**7. Impacted Users:** 
Is this happening to everyone? To a specific cohort? Do we have analytics indicating how widespread the issue is?

**8. Workaround (If any):** 
Is there a way users can bypass the issue for now while a fix is developed?

**9. Artifacts:** 
(Attach screenshots, screen recordings, network payload HAR files, server log traces).