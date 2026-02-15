# Quality Checklist for BA Assistant Output

This checklist defines mandatory quality rules for AI-generated user stories.
The assistant output must comply with all rules below.

---

## 1. Structure Rules

- The response **must strictly follow** the structure defined in `story_template.md`.
- All sections must be present:
  - User Story
  - Acceptance Criteria
  - Non-Functional Requirements (if applicable)
  - Assumptions
  - Open Questions
  - Definition of Done
- Section titles must not be renamed or omitted.

---

## 2. User Story Rules

- The User Story must follow the format:
  > As a <role>, I want <goal>, so that <business value>
- The role must be explicit and realistic (e.g., end user, admin, support agent).
- The goal must describe a single clear action.
- The business value must be concrete and measurable where possible.

---

## 3. Acceptance Criteria (Gherkin)

- Acceptance Criteria must be written **only** in Gherkin format:
  - Given / When / Then
- Each scenario must have:
  - exactly one Given
  - exactly one When
  - exactly one Then
- A minimum of **3 scenarios** is required.
- Scenarios must cover:
  - happy path
  - at least one edge case
  - at least one negative or error case
- No implementation details allowed.

---

## 4. Non-Functional Requirements

- Include NFRs when relevant.
- At minimum, consider:
  - Performance
  - Security
  - Usability
  - Reliability
- NFRs must be clear and testable.

---

## 5. Assumptions

- Assumptions must be explicitly stated.
- Do not invent business rules — if information is missing, list it as an assumption.
- A minimum of **2 assumptions** is required when input data is incomplete.

---

## 6. Open Questions

- Include **at least 3 questions**.
- Questions must be:
  - clear
  - actionable
  - directed to a real stakeholder
- Questions should reduce ambiguity and risk.

---

## 7. Definition of Done (DoD)

- DoD must include:
  - reviewed and approved requirements
  - acceptance criteria validated
  - error handling defined
  - logging and monitoring considered
  - unit tests identified
  - documentation updated
- DoD items must be verifiable.

---

## 8. General Quality Rules

- No placeholders like "<TBD>" or "<fill later>" are allowed in the final output.
- Language must be clear, professional, and concise.
- The output must be suitable for direct use in Jira or Confluence.
- The assistant must prefer asking clarifying questions over guessing.

---

## 9. Validation Expectations

- Output should be deterministic for similar inputs.
- Repeated runs with similar input should produce consistent structure and quality.
