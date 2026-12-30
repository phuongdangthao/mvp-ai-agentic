# Requirement Analysis Report

## 1. Report Information

  ---------------------------------------------------------------------------------------------------------------
  Field                               Details
  ----------------------------------- ---------------------------------------------------------------------------
  User Story ID                       \[ADO work item ID\]

  User Story Title                    \[Title\]

  User Story Revision                 \[Revision or baseline reference\]

  Project / Feature                   \[Project or feature\]

  Analysis Date                       \[Date\]

  Prepared By                         \[Name / AI Agent identity and version, if available\]

  Assigned User Story QC              \[Name or role, if known\]

  Linked Open Questions Task          \[Task ID and current status, or Not found / Not applicable\]

  Report Location                     `TestDesign/RequirementAnalysis/US-<UserStoryID>/requirement-analysis.md`
  ---------------------------------------------------------------------------------------------------------------

## 2. User Story Overview

### 2.1 User Story Description

\[Summarize the source description without changing its meaning. Link or
reference the original ADO work item.\]

### 2.2 Business Context and Expected Outcome

\[Describe the business purpose, actor and intended outcome supported by
the available source.\]

### 2.3 Scope

**In scope** - \[Item\]

**Out of scope** - \[Item, only when supported by an authoritative
source\]

**Scope uncertainties** - \[Unclear or unconfirmed scope items\]

## 3. Requirement Baseline and References

  ---------------------------------------------------------------------------
  Source ID /     Source Type    Revision /     Relevance      Availability
  Reference                      Date                          
  --------------- -------------- -------------- -------------- --------------
  \[US ID\]       User Story     \[Revision\]   Primary        Available
                                                requirement    

  \[AC            Acceptance     \[Revision\]   Acceptance     Available
  reference\]     Criterion                     condition      

  \[Reference\]   Design / API / \[Revision\]   Supporting     \[Status\]
                  linked work                   detail         
                  item                                         
  ---------------------------------------------------------------------------

Record missing or inaccessible sources and explain their impact. Do not
treat an unavailable reference as reviewed.

## 4. Acceptance Criteria Analysis

Review every Acceptance Criterion individually.

  ------------------------------------------------------------------------------------
  AC          Requirement   Clarity          Testability      Identified   Analysis /
  Reference   Summary                                         Issue        Notes
  ----------- ------------- ---------------- ---------------- ------------ -----------
  AC-01       \[Summary\]   Clear /          Testable /       \[Finding ID \[Notes\]
                            Ambiguous        Partially        or None\]    
                                             testable / Not                
                                             testable                      

  AC-02       \[Summary\]   \[Assessment\]   \[Assessment\]   \[Finding ID \[Notes\]
                                                              or None\]    
  ------------------------------------------------------------------------------------

### 4.1 Overall Acceptance Criteria Assessment

\[Summarize completeness, consistency, observability and any missing
conditions. Do not create test scenarios in this section.\]

## 5. Requirement Gaps and Ambiguities

  ------------------------------------------------------------------------------------------------------------
  Finding   Category       Source / AC     Description   Impact       Proposed          Owner         Status
  ID                                                                  Clarification                   
  --------- -------------- --------------- ------------- ------------ ----------------- ------------- --------
  RA-001    \[Category\]   \[Reference\]   \[Finding\]   \[Impact\]   \[Question or     PO /          Open
                                                                      clarification\]   Requirement   
                                                                                        Owner / QC /  
                                                                                        Other         

  ------------------------------------------------------------------------------------------------------------

Use the categories defined in the Requirement Analysis Skill. If no
issues are identified, state:
`No requirement gaps or ambiguities identified from the sources reviewed.`

## 6. Dependencies and Assumptions

### 6.1 Dependencies

  -------------------------------------------------------------------------------------
  Dependency       Source /        Affected AC Availability   Impact if    Owner / Next
                   Reference       / Area                     Missing      Action
  ---------------- --------------- ----------- -------------- ------------ ------------
  \[Dependency\]   \[Reference\]   \[AC\]      Available /    \[Impact\]   \[Action\]
                                               Missing /                   
                                               Unconfirmed                 

  -------------------------------------------------------------------------------------

### 6.2 Assumptions

  ---------------------------------------------------------------------------------------
  Assumption   Assumption       Reason It    Affected AC /   Confirmation   Status
  ID                            Was          Area            Needed From    
                                Considered                                  
  ------------ ---------------- ------------ --------------- -------------- -------------
  ASM-001      \[Assumption\]   \[Reason\]   \[Reference\]   \[PO /         Unconfirmed
                                                             Requirement    
                                                             Owner / QC\]   

  ---------------------------------------------------------------------------------------

Do not treat assumptions as approved requirements.

## 7. Open Questions Assessment

  -----------------------------------------------------------------------------------------
  Question   Question /     Existing    Product     Testing         Affected   Current
  ID         Summary        Task Status Answer      Disposition     AC / Work  Assessment
  ---------- -------------- ----------- ----------- --------------- ---------- ------------
  OQ-001     \[Question\]   New /       \[Answer or \[Disposition   \[AC\]     \[Effect on
                            Resolved    Pending\]   or Pending\]               analysis\]
                            partially /                                        
                            Resolved /                                         
                            Remove                                             

  -----------------------------------------------------------------------------------------

-   Linked Open Questions Task: \[ID / Not found / Not applicable\]
-   Discussion entries reviewed: \[Yes / No / Not available\]
-   Duplicate questions avoided: \[Yes / No / Not applicable\]
-   Questions requiring follow-up: \[References\]

Only a human team member may mark a question `Remove`, with a reason.
The AI Agent must not close the Open Questions Task.

## 8. Definition of Ready Assessment

Assess against `Knowledge/definition-of-ready.md`.

  -----------------------------------------------------------------------
  Readiness Area    Result            Evidence / Gap    Affected Work /
                                                        Next Action
  ----------------- ----------------- ----------------- -----------------
  Approval and      Met / Not met /   \[Evidence\]      \[Action\]
  scope             Partial / Unknown                   

  Traceable         Met / Not met /   \[Evidence\]      \[Action\]
  baseline          Partial / Unknown                   

  Actor and outcome Met / Not met /   \[Evidence\]      \[Action\]
                    Partial / Unknown                   

  Acceptance        Met / Not met /   \[Evidence\]      \[Action\]
  Criteria          Partial / Unknown                   

  Dependencies and  Met / Not met /   \[Evidence\]      \[Action\]
  references        Partial / Unknown                   

  Open Questions    Met / Not met /   \[Evidence\]      \[Action\]
                    Partial / Unknown                   

  Change control    Met / Not met /   \[Evidence\]      \[Action\]
                    Partial / Unknown                   

  Source            Met / Not met /   \[Evidence\]      \[Action\]
  traceability      Partial / Unknown                   
  -----------------------------------------------------------------------

## 9. Readiness Outcome

**AI-proposed outcome:** \[Ready / Ready with unaffected work only / Not
Ready\]

**Rationale:**\
\[Explain the proposed outcome based on the evidence above.\]

### 9.1 Work Ready for Analysis

  AC / Work Area     Evidence of Readiness   Notes
  ------------------ ----------------------- -----------
  \[AC reference\]   \[Reason\]              \[Notes\]

### 9.2 Blocked Work

  --------------------------------------------------------------------------
  AC / Work Area Blocking Issue Impact         Owner          Required
                                                              Action
  -------------- -------------- -------------- -------------- --------------
  \[AC           \[Finding /    \[Impact\]     \[Owner\]      \[Action\]
  reference\]    Open                                         
                 Question\]                                   

  --------------------------------------------------------------------------

For `Ready with unaffected work only`, explicitly distinguish ready and
blocked work. Do not finalize scenarios or Test Cases for blocked
requirements.

## 10. Recommendations and Next Actions

  ----------------------------------------------------------------------------
  \#          Action       Owner       Priority    Dependency /    Target /
                                                   Finding         Next Review
  ----------- ------------ ----------- ----------- --------------- -----------
  1           \[Action\]   \[Owner\]   High /      \[Reference\]   \[Date or
                                       Medium /                    event\]
                                       Low                         

  ----------------------------------------------------------------------------

### Handover to Test Design

-   Acceptance Criteria ready for test design: \[References\]
-   Acceptance Criteria blocked: \[References\]
-   Risks and testing considerations: \[Summary\]
-   Source and traceability notes: \[References\]
-   Clarifications required before affected work proceeds:
    \[References\]

## 11. Review and Record

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  Analysis status                     Complete / Partially complete /
                                      Blocked

  AI-proposed readiness outcome       \[Outcome\]

  Human readiness authorization, if   \[Decision-maker, decision and date
  required                            / Pending / Not required under
                                      project governance\]

  Reviewer                            \[Name / Role / Pending\]

  Report version                      \[Version or revision\]

  Source baseline                     \[User Story revision and AC
                                      references\]
  -----------------------------------------------------------------------

**Important:** This report records analysis and an AI-proposed readiness
outcome. It does not approve product requirements, scope changes, the
User Story or Gate 02.
