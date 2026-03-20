# Bug Lifecycle

This document describes how defects are reported, validated, prioritized, and resolved throughout the development process. A clear lifecycle ensures transparency, consistent handling of issues, and predictable turnaround times across teams.

## Purpose of the Bug Lifecycle
The bug lifecycle provides a shared understanding of how defects move from discovery to closure. It helps teams manage priorities, reduce ambiguity, and maintain a reliable flow of communication between QA, engineering, and product.

## Lifecycle Stages

### New
A defect is created and awaiting initial review. At this stage, QA provides clear reproduction steps, expected vs. actual results, environment details, and any supporting logs or screenshots.

### Triage
The team reviews the defect to determine severity, priority, ownership, and whether additional information is needed. Product and engineering collaborate with QA to confirm impact and next steps.

### In Progress
Engineering has accepted the defect and is actively working on a fix. Status updates should be shared during standups or through the tracking system.

### Ready for QA
The fix has been deployed to the appropriate environment and is ready for validation. QA verifies the behavior against the original steps and checks for regressions in related areas.

### Verified
QA confirms that the issue is resolved and no longer reproducible. If the fix introduces new issues, the defect may be reopened or a new defect may be created.

### Closed
The defect is fully resolved, validated, and no further action is required. Closed defects may be referenced during retrospectives or quality reviews.

## Severity & Priority
Severity and priority help teams understand the impact and urgency of a defect.

- **Severity** reflects how much the issue affects functionality or users  
- **Priority** reflects how quickly the issue needs to be addressed  

Typical severity levels include:

- Critical — System unusable or major functionality blocked  
- High — Significant impact with no workaround  
- Medium — Noticeable issue with a reasonable workaround  
- Low — Minor issue, cosmetic, or low impact  

Priority is determined collaboratively during triage.

## Reopened Defects
A defect may be reopened if:

- The issue is still reproducible  
- The fix only partially resolves the problem  
- A regression is introduced in a related area  

Reopened defects follow the same lifecycle as new ones but may be escalated depending on impact.

## Communication Expectations
Clear communication ensures smooth defect handling:

- QA provides detailed, reproducible steps  
- Engineering updates status as work progresses  
- Product clarifies business impact when needed  
- All teams review blockers during standups  
- High‑severity issues are escalated immediately  

## Bug Lifecycle Flow (Text Version)
A simple representation of the lifecycle:

New → Triage → In Progress → Ready for QA → Verified → Closed

Reopened defects return to the triage stage.
