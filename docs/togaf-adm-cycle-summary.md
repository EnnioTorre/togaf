# TOGAF Enterprise Architecture Development Method (ADM) Cycle
## Comprehensive Phase Matrix, Inputs, Scope & Deliverables Guide

> **Notice:** Personal study material for the TOGAF® Enterprise Architecture Foundation exam — for my own studies only, not intended for redistribution. Content is based on The Open Group's TOGAF Standard and the TOGAF EA Foundation Study Guide; TOGAF® is a registered trademark of The Open Group and all rights remain with their respective owners.

---

### Executive Overview

The **TOGAF Architecture Development Method (ADM)** is an iterative, multi-phase methodology for developing, managing, and maintaining Enterprise Architectures. The ADM cycle forms the core of the TOGAF Standard, providing a repeatable process for architecture definition, transition planning, governance, and ongoing change management.

This guide provides an end-to-end reference of all ADM phases, outlining the core scope, inputs required from preceding stages, and key outputs produced for downstream phases.

---

### Visual ADM Cycle Diagram

```
                       +-----------------------------------+
                       |        PRELIMINARY PHASE          |
                       |  Framework & Capability Setup     |
                       +-----------------+-----------------+
                                         |
                                         v
                       +-----------------+-----------------+
                       |       PHASE A: VISION             |
                       |  Scope, Vision & Approval         |
                       +-----------------+-----------------+
                                         |
                                         v
      +----------------------------------+----------------------------------+
      |                                  |                                  |
      v                                  v                                  v
+-----+-------------------+    +---------+---------------+    +-------------+-----------+
| PHASE B: BUSINESS       |    | PHASE C: IS ARCH      |    | PHASE D: TECHNOLOGY     |
| Business Models & Scenarios | | Data & App Architecture|    | Infrastructure & Platforms|
+-----+-------------------+    +---------+---------------+    +-------------+-----------+
      |                                  |                                  |
      +----------------------------------+----------------------------------+
                                         |
                                         v
                       +-----------------+-----------------+
                       | PHASE E: OPPORTUNITIES & SOLUTIONS|
                       | Work Packages & Transition Arch   |
                       +-----------------+-----------------+
                                         |
                                         v
                       +-----------------+-----------------+
                       | PHASE F: MIGRATION PLANNING       |
                       | Roadmap, Costs & Portfolio Alignment|
                       +-----------------+-----------------+
                                         |
                                         v
                       +-----------------+-----------------+
                       | PHASE G: GOVERNANCE               |
                       | Implementation Oversight & SBBS   |
                       +-----------------+-----------------+
                                         |
                                         v
                       +-----------------+-----------------+
                       | PHASE H: CHANGE MANAGEMENT        |
                       | Value Realization & Maintenance   |
                       +-----------------+-----------------+
                                         ^
                                         |  (Triggers New Cycle / Iteration)
                                         +

               =========================================================
               CENTRAL PHASE: CONTINUOUS REQUIREMENTS MANAGEMENT
               =========================================================
               Receives, prioritizes, and feeds architectural requirements
               across ALL phases (Preliminary through Phase H) continuously.
```

---

### ADM Phase Summary Matrix

| ADM Phase | Core Scope & Purpose | Inputs (From Prior Stage / Repository) | Outputs & Deliverables (To Next Stage) |
| :--- | :--- | :--- | :--- |
| **Preliminary Phase** | Establish EA Capability, define principles, tailor framework, and set governance principles. | • Business strategy & drivers<br>• Board directives & enterprise context<br>• Existing organizational frameworks | • Organizational Model for EA<br>• Architecture Principles<br>• Tailored Architecture Framework<br>• Governance Framework |
| **Phase A: Architecture Vision** | Define cycle scope, identify stakeholders, map business scenarios, build Target Architecture vision, and secure formal approval. | • Request for Architecture Work<br>• Architecture Principles<br>• Business strategy & enterprise goals | • Approved Statement of Architecture Work<br>• Architecture Vision<br>• Architecture Definition Document (draft)<br>• Communications Plan |
| **Phase B: Business Architecture** | Develop Target Business Architecture (capabilities, value streams, processes) supporting Vision and perform gap analysis. | • Statement of Architecture Work<br>• Architecture Vision<br>• Architecture Definition Document (draft)<br>• Architecture Principles | • Business Architecture (populates ADD)<br>• Architecture Requirements Spec (draft)<br>• Candidate Architecture Roadmap components<br>• Gap Analysis results |
| **Phase C: IS Architectures** | Develop Target Data and Application Architectures to support business services and data flows. | • Statement of Architecture Work<br>• Architecture Vision<br>• Business Architecture<br>• Architecture Definition Document (draft) | • Data & Application Architectures (updates ADD)<br>• Architecture Requirements Spec (updated)<br>• Candidate Architecture Roadmap components |
| **Phase D: Technology Architecture** | Develop Target Technology Architecture for IT infrastructure, software platforms, networking, and cloud services. | • Statement of Architecture Work<br>• Architecture Vision<br>• Business & IS Architectures<br>• Architecture Definition Document (draft) | • Technology Architecture (completes core ADD)<br>• Architecture Requirements Spec (finalized)<br>• Candidate Architecture Roadmap components |
| **Phase E: Opportunities & Solutions** | Conduct initial implementation planning, evaluate delivery options, group gaps into work packages, and define Transition Architectures. | • Core Architecture Definition Document (B, C, D)<br>• Architecture Requirements Spec<br>• Candidate Architecture Roadmap components | • Architecture Vision (updated)<br>• Transition Architectures (if incremental)<br>• Architecture Roadmap (consolidated draft)<br>• Implementation & Migration Plan (draft) |
| **Phase F: Migration Planning** | Finalize Implementation & Migration Plan, conduct cost/benefit and risk assessments, and align with enterprise portfolio. | • Architecture Definition Document & Transition Arch.<br>• Architecture Roadmap (draft)<br>• Implementation & Migration Plan (draft)<br>• Portfolio Governance models | • Finalized Architecture Roadmap<br>• Finalized Implementation & Migration Plan<br>• Reusable Solution Building Blocks (SBBs)<br>• Architecture Contracts (draft) |
| **Phase G: Implementation Governance** | Provide architectural oversight during implementation projects to ensure conformance with Target Architecture and manage Change Requests. | • Finalized Architecture Roadmap<br>• Implementation & Migration Plan<br>• Architecture Contracts<br>• Architecture Definition Document | • Signed Architecture Contracts<br>• Compliance Assessments<br>• Implementation-driven Change Requests<br>• Deployed Solution Building Blocks |
| **Phase H: Change Management** | Establish procedures for managing change to baseline architecture, monitor value realization, and evaluate maintenance vs. new ADM cycle. | • Architecture Contracts<br>• Compliance Assessments<br>• Change Requests<br>• Strategic business & tech shifts | • Architecture Updates<br>• Change Requests (triggering new ADM cycle)<br>• Request for Architecture Work (new cycle)<br>• Updated Architecture Repository |
| **Requirements Management** | Continuous process of capturing, storing, prioritizing, and evaluating architecture requirements across all ADM phases. | • Stakeholder concerns & priorities<br>• Business Scenarios<br>• Requirements generated in any ADM Phase (A–H) | • Architecture Requirements Spec (updated)<br>• Requirements Impact Assessment<br>• Continuous feedback to active phases |

---

### Detailed ADM Phase Specifications

#### 1. Preliminary Phase
* **Objective**: Prepare the organization to undertake successful Enterprise Architecture projects.
* **Key Inputs**: Business strategy, board directives, existing IT and business frameworks, enterprise context.
* **Key Deliverables**: 
  * *Organizational Model for Enterprise Architecture* (roles, responsibilities, governance structures).
  * *Architecture Principles* (enduring rules and guidelines shaping architectural decisions).
  * *Tailored Architecture Framework* (adapted TOGAF methodology suited to enterprise needs).

#### 2. Phase A: Architecture Vision
* **Objective**: Define the scope of the architecture effort, identify key stakeholders, create a high-level vision of the Target Architecture, and gain executive sponsorship.
* **Key Inputs**: Request for Architecture Work, Architecture Principles, business goals.
* **Key Deliverables**:
  * *Architecture Vision*: High-level summary of proposed target architecture and business value.
  * *Statement of Architecture Work*: Scope, resources, schedule, and contract for the cycle.
  * *Architecture Definition Document (Draft)*: Initial container for domain models.
  * *Communications Plan*: Strategy for engaging and informing stakeholders.

#### 3. Phase B: Business Architecture
* **Objective**: Describe the baseline and target business architectures (capabilities, value streams, organization structure, business processes) and analyze gaps.
* **Key Inputs**: Statement of Architecture Work, Architecture Vision, Architecture Principles.
* **Key Deliverables**:
  * *Business Architecture Models* (value streams, capability maps, business processes).
  * *Gap Analysis Results* (identified business gaps between baseline and target).
  * *Candidate Architecture Roadmap Components* (business transition steps).

#### 4. Phase C: Information Systems Architectures (Data & Application)
* **Objective**: Develop baseline and target architectures for Data and Application domains to support the Business Architecture.
* **Key Inputs**: Business Architecture outputs, Architecture Vision, Statement of Architecture Work.
* **Key Deliverables**:
  * *Data Architecture* (data models, data flows, data governance).
  * *Application Architecture* (application portfolio, integration services, interface maps).
  * *Updated Architecture Definition Document* (incorporating Data and App domains).

#### 5. Phase D: Technology Architecture
* **Objective**: Develop target technology architecture (infrastructure, cloud services, networking, hardware, middleware) that supports IS and Business layers.
* **Key Inputs**: Business, Data, and Application Architecture outputs, Architecture Vision.
* **Key Deliverables**:
  * *Technology Architecture Models* (infrastructure diagrams, node connectivity, platform services).
  * *Finalized Architecture Definition Document* (complete baseline & target across all 4 domains).
  * *Finalized Architecture Requirements Specification*.

#### 6. Phase E: Opportunities & Solutions
* **Objective**: Review gap analysis, consolidate candidate roadmap components, identify work packages, and define Transition Architectures if direct implementation is not feasible.
* **Key Inputs**: Complete Architecture Definition Document (Phases B–D), Architecture Requirements Specification.
* **Key Deliverables**:
  * *Transition Architectures* (intermediate enterprise states providing incremental value).
  * *Draft Architecture Roadmap* (consolidated timeline of work packages).
  * *Draft Implementation & Migration Plan*.

#### 7. Phase F: Migration Planning
* **Objective**: Finalize the Architecture Roadmap and detailed Implementation and Migration Plan in coordination with portfolio and project managers.
* **Key Inputs**: Draft Architecture Roadmap, Transition Architectures, enterprise portfolio governance guidelines.
* **Key Deliverables**:
  * *Finalized Architecture Roadmap*.
  * *Finalized Implementation & Migration Plan* (prioritized work packages, resource allocations, risk mitigations).
  * *Architecture Contracts (Draft)* (agreements for implementation teams).

#### 8. Phase G: Implementation Governance
* **Objective**: Provide architectural oversight for implementation projects, ensure compliance with the Target Architecture, and issue Architecture Contracts.
* **Key Inputs**: Finalized Architecture Roadmap, Implementation & Migration Plan, Architecture Contracts.
* **Key Deliverables**:
  * *Signed Architecture Contracts*.
  * *Compliance Assessments* (reviews of project deliverables against target architecture).
  * *Deployed Solution Building Blocks (SBBs)*.

#### 9. Phase H: Architecture Change Management
* **Objective**: Ensure that the architecture responds to organizational changes and strategic business/technology shifts, managing architecture value realization.
* **Key Inputs**: Compliance assessments, business strategy updates, technology innovation opportunities.
* **Key Deliverables**:
  * *Architecture Updates* (maintenance updates to existing baseline).
  * *New Request for Architecture Work* (initiating a fresh ADM cycle when strategic changes occur).

#### 10. Requirements Management
* **Objective**: Continuously manage architecture requirements throughout all phases of the ADM.
* **Key Inputs**: Stakeholder requirements, business scenarios, phase findings.
* **Key Deliverables**:
  * *Updated Architecture Requirements Specification*.
  * *Requirements Impact Assessments*.

---

### Core Artifact Relationships & Lifecycle

1. **Architecture Definition Document (ADD)**: Created in Phase A as a draft, progressively populated in Phases B, C, and D with domain architectures, and refined with Transition Architectures in Phase E.
2. **Architecture Requirements Specification**: Accompanying document to the ADD that captures quantitative, non-functional, and explicit technical requirements.
3. **Statement of Architecture Work**: Approved at the end of Phase A; defines the scope, contract, and plan for executing the current ADM cycle.
4. **Architecture Roadmap & Implementation Plan**: Drafted in Phase E, finalized in Phase F, and enforced through governance in Phase G.
