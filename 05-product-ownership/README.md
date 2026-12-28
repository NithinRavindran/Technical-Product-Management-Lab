# Product Ownership in Delivery

## Purpose
Show how product intent is translated into a prioritised, understandable and testable backlog that engineering and QA can execute.

## Product Owner responsibilities represented here
- Clarify user and business problems.
- Maintain product goals and scope boundaries.
- Order the backlog using value, urgency, risk and dependencies.
- Explain trade-offs to stakeholders.
- Define stories and acceptance criteria with the team.
- Review completed work against agreed acceptance conditions.
- Incorporate feedback into subsequent prioritisation.

## Example story format
**As a** [user / role], **I want** [capability], **so that** [outcome].

### Acceptance criteria (Given / When / Then)
- **Given** [initial context]
- **When** [user or system action]
- **Then** [observable expected result]

Add alternate, validation, permission, error and boundary conditions where relevant.

## Backlog item template
| Field | Description |
|---|---|
| Title | Short outcome-oriented name |
| User / stakeholder | Who benefits or is affected |
| Problem | Need or friction being addressed |
| Expected outcome | What changes for the user or business |
| Scope | Included behaviour |
| Exclusions | Explicitly out of scope |
| Acceptance criteria | Observable conditions of acceptance |
| Priority | Relative order and rationale |
| Dependencies | Required teams, systems or decisions |
| Risks / assumptions | Uncertainty and validation plan |
| Release target | Intended release / milestone |

## Prioritisation approach
Use a transparent model rather than treating a score as the decision itself. Consider:
- User and business value.
- Strategic alignment.
- Time criticality.
- Risk reduction or opportunity enablement.
- Effort and technical complexity.
- Dependencies and sequencing.

RICE or MoSCoW can support discussion; assumptions and decision rationale should remain visible.

## Definition of Ready prompts
- Problem and intended outcome are understood.
- Scope and exclusions are clear.
- Acceptance criteria are testable.
- Dependencies and assumptions are visible.
- Design / API / data questions have owners.
- The team can estimate or identify what remains uncertain.

## Definition of Done prompts
- Agreed acceptance criteria are met.
- Code review and relevant tests are complete.
- Security, performance and accessibility requirements are considered where applicable.
- Documentation and operational notes are updated.
- Known defects and limitations are recorded.
- Release and support ownership are clear.
