<p align="center">
  <img
    src="https://github.com/user-attachments/assets/dd7937c2-b865-4025-bfbc-6a7c08545d0f"
    alt="OWARU Logo"
    width="700"
  />
</p>

**OWARU** is an educational technology platform that helps engineering students strengthen project-management and leadership skills through interactive exercises, system-dynamics simulations, immediate feedback, and personalized progress tracking.

This repository documents my contributions to OWARU during my **professional internship from August to December 2025**, including full-stack development for the student dashboard and research, interpretation, and documentation of simulation models for project-management education.

> [!NOTE]
> This is a public portfolio case study. OWARU's source code, internal tickets, databases, credentials, unpublished research materials, academic records, and proprietary assets are not included.

---

## Overview

Traditional engineering education often explains project management through frameworks, formulas, and retrospective case studies. OWARU complements that theory with a safe environment in which students can make decisions, observe their consequences over time, receive feedback, and repeat an exercise with a different strategy.

The platform organizes learning experiences around project-management knowledge areas and combines:

- **Interactive exercises** that transform theory into decision-making scenarios.
- **System-dynamics simulations** that expose delays, rework, capacity constraints, quality trade-offs, and changing demand.
- **Immediate feedback** based on the decisions and results of each exercise.
- **Personal progress tracking** for completed activities, assessments, and learning areas.
- **A modern web architecture** connecting a Next.js frontend, a Django backend, and PostgreSQL persistence.

> [!IMPORTANT]
> This README distinguishes between OWARU's broader product capabilities, team-level internship outcomes, and the work I personally performed. It does not claim sole authorship of the platform.

---

## Official Project

<p align="center">
  <a href="https://info.owaru.app/">
    <img src="https://img.shields.io/badge/Visit_Official_OWARU_Website-3BB98C?style=for-the-badge" alt="Visit the official OWARU website" />
  </a>
</p>

<p align="center">
  Learn more about the platform, its educational approach, and its public experience at <a href="https://info.owaru.app/">info.owaru.app</a>.
</p>

> [!NOTE]
> The official website and platform are owned and maintained by their respective owners. This portfolio repository is not an official distribution, support channel, or operational instance of OWARU.

---

## Internship Context

| Item | Description |
|---|---|
| Project | OWARU |
| Period | August - December 2025 |
| Experience | Professional internship in Computer Systems Engineering |
| Primary Role | Full-Stack Development and Simulation Research |
| Working Model | Scrum sprints, recurring team meetings, reviews, and continuous documentation |
| Main Stack | Next.js, React, Django, Python, PostgreSQL, REST APIs, Apache ECharts |
| Main Deliverables | Student dashboard, frontend-backend integration, interface refinement, simulation research, scenario definition, and technical documentation |

The internship began with architecture onboarding, local environment setup, database analysis, repository review, and training in Django and the team's Scrum process. The work then progressed from the student dashboard to simulation research and documentation.

---

## Project Goals

The internship project aimed to:

- Deliver the first integrated functional version of OWARU.
- Connect the Next.js frontend with the Django backend through REST-style interfaces.
- Support user accounts and persistent learning progress through PostgreSQL.
- Provide students with a dashboard summarizing their recent activity and progress.
- Prepare a consistent interface for exercises, assessments, feedback, and simulations.
- Translate project-management research into interactive learning scenarios.
- Model complex project behavior through stocks, flows, delays, and feedback loops.
- Allow students to experiment with capacity, quality, concurrency, demand, and rework decisions.
- Present simulation results through understandable metrics and visualizations.
- Align educational content with Project Management Institute knowledge areas.
- Preserve technical and academic decisions through continuous documentation.

---

## Product Areas

| Area | Main Capabilities | Internship Status |
|---|---|---|
| Student Dashboard | Recent exercises, calendar, latest assessment, and personal progress | Functional internship deliverable |
| User and Progress Management | Authentication, user data, completed activities, scores, and progress records | Integrated at project level |
| Exercise Experience | Scenario presentation, configurable variables, execution, results, and feedback | Functional prototype |
| System-Dynamics Simulations | Basic Design, Detail Design, and Customer Demand demonstrations | Demonstrated in the final internship release |
| Gamified Learning | Scores, progress indicators, achievement concepts, and incremental learning paths | Initial layer documented in the prototype |
| Data Visualization | Progress components, simulation metrics, time-series results, and visual feedback | Integrated progressively |
| Research and Instructional Design | PMI-aligned exercises and research-based simulation scenarios | Ongoing during the internship |
| Public Information Site | Product benefits, characteristics, platform previews, and contact experience | Available through the official website |

---

## How OWARU Works

OWARU connects structured educational content with interactive simulations and persistent student progress.

```mermaid
flowchart TD
    S["Engineering Student"] --> UI["Next.js Learning Interface"]
    UI --> API["Django REST Layer"]
    API --> SIM["System-Dynamics Models"]
    API --> DB["PostgreSQL"]
    SIM --> API
    API --> UI
    UI --> F["Visual Results and Feedback"]
```

A representative learning workflow is:

```text
Open an exercise or simulation
        ↓
Review the project scenario and learning objective
        ↓
Adjust permitted decision variables
        ↓
Submit the scenario to the backend
        ↓
Execute the system-dynamics model
        ↓
Return metrics and time-series results
        ↓
Visualize trade-offs and immediate feedback
        ↓
Record completion and update personal progress
        ↓
Reflect, modify the strategy, and try again
```

---

## My Contributions

My work covered five connected areas: dashboard backend support, frontend implementation, full-stack integration, interface consistency, and simulation research.

| Contribution | Work Performed | Result |
|---|---|---|
| Dashboard Backend | Analyzed the relational model and existing Django structure, then developed and adapted backend functions required by the student dashboard | Dashboard data became available for frontend integration |
| Dashboard Frontend | Implemented views for recent exercises, the latest assessment, calendar information, and progress indicators | Delivered the primary student dashboard experience |
| Data Visualization | Studied and applied Apache ECharts concepts for progress and educational data presentation | Supported clear visual communication of student activity |
| API Integration | Worked on schemas, payload interpretation, and the connection between Django responses and Next.js components | Completed the dashboard's frontend-backend flow |
| Interface Refinement | Unified text and component styles, corrected inconsistent layouts, and developed exercise-feedback interface elements | Improved visual coherence and navigation consistency |
| Research Translation | Studied concurrent engineering and system-dynamics literature, including feedback loops, capacity, rework, and stage overlap | Converted research findings into practical simulation criteria |
| Simulation Scenarios | Defined variables, constraints, defaults, outcomes, and narrative contexts for project-management exercises | Prepared research-backed scenarios for platform integration |
| Technical Documentation | Produced weekly progress reports, research synthesis, model definitions, and final technical presentations | Preserved decisions, limitations, and future work |

---

## 1. Student Dashboard

The student dashboard was my principal full-stack development assignment during the first half of the internship.

The delivered interface brought together:

- A list of the student's most recent exercises.
- Completion indicators for each recent activity.
- A monthly calendar component.
- The most recent assessment and its score.
- A visual representation of overall progress.
- Navigation consistent with the rest of the OWARU student experience.

The work progressed from backend and database analysis to interface construction and final API integration.

```text
Analyze existing Django models and repository structure
        ↓
Implement dashboard data functions
        ↓
Create frontend sections and reusable components
        ↓
Build calendar and progress visualizations
        ↓
Define or adapt integration schemas
        ↓
Connect the Next.js views to Django
        ↓
Validate displayed data and refine the interface
```

> [!NOTE]
> The dashboard was developed within an existing collaborative codebase. My contribution focused on the assigned student-dashboard workflow and its integration rather than the complete OWARU interface.

---

## 2. Frontend-Backend Integration

Connecting the dashboard required aligning two previously separate areas of the system.

The integration work included:

- Understanding the active development branch and adapting earlier work to its structure.
- Reviewing Django models, views, and database relationships.
- Identifying the data required by each dashboard component.
- Preparing schemas and predictable response structures.
- Mapping backend values to React components.
- Correcting data presentation after integration tests.
- Coordinating with technical mentors when framework-specific behavior required review.

This process reinforced the importance of stable contracts between services. A functional endpoint is not sufficient unless naming, types, optional values, and UI expectations are also aligned.

| Layer | Responsibility |
|---|---|
| PostgreSQL | Stores users, learning progress, scores, exercises, and related records. |
| Django Models and Logic | Represents domain data and prepares dashboard information. |
| API Schemas | Defines how backend data is serialized for the client. |
| Next.js Components | Requests, interprets, and presents the information. |
| Dashboard UI | Gives the student a concise view of activity and progress. |

---

## 3. Interface and Visualization Work

After the dashboard structure was established, I worked on visual consistency and reusable presentation patterns.

This included:

- Defining common text and component styles.
- Applying shared styles across pages.
- Correcting components with inconsistent spacing or presentation.
- Designing the feedback area used after exercises.
- Studying Apache ECharts for progress and result visualization.
- Creating calendar and progress components for the student dashboard.
- Refining the final dashboard after real backend data was available.

The objective was not only aesthetic consistency. A simulation platform depends on clear information hierarchy because students must distinguish scenario context, decision variables, outcomes, and feedback without confusing one with another.

---

## 4. System-Dynamics Research

The second major stage of my internship focused on understanding the research behind OWARU's simulation experiences.

I studied a concurrent-development model based on project stages such as basic design, detailed design, production preparation, and production. The research highlighted three important feedback structures:

| Feedback Structure | Educational Meaning |
|---|---|
| Learning within a stage | Repetition and experience can improve productivity over time. |
| Downstream-to-upstream feedback | Later stages can reveal information that improves earlier decisions. |
| Upstream-to-downstream contamination | Errors passed forward can create rework and quality problems in later stages. |

The analysis showed why neither fully sequential work nor uncontrolled overlap is universally optimal. Students need to reason about the balance among speed, feedback, quality, capacity, and rework.

Research activities included:

- Structured reading of the source model and its assumptions.
- Identification of stocks, flows, delays, and feedback loops.
- Extraction of relevant variables and quantitative relationships.
- Comparison of sequential and concurrent project strategies.
- Translation of research findings into decisions a student could manipulate.
- Exploration of Vensim for interpreting system-dynamics diagrams.
- Documentation of constraints, default values, and expected model behavior.

> [!IMPORTANT]
> The research models are educational abstractions. They support structured experimentation but do not predict the outcome of a real engineering project with guaranteed accuracy.

---

## 5. Simulation Scenario Definition

My reports document research and scenario-definition work across Basic Design, Production Process, Financial Flow, and Customer Demand. The final internship demonstration presented three integrated experiences: Basic Design, Customer Demand, and Detail Design.

### Basic Design

The Basic Design scenario explores how capacity and quality decisions affect progress and rework during an early design stage.

Representative decisions and outputs include:

- Maximum design capacity.
- Total required designs.
- Defect-detection delay.
- Defect-correction delay.
- Design error factor.
- Completed designs.
- Detected, corrected, and undetected defects.
- Resulting design quality.

### Customer Demand

The Customer Demand scenario explores how production capacity and delivery expectations influence orders, cancellations, backlog, and market perception.

Representative concepts include:

- Initial potential market.
- Prospecting delay.
- Production cycle target.
- Scheduled first delivery.
- Maximum production capacity.
- Order fulfillment rate.
- Customer-order backlog.
- Accumulated cancellations.
- Perceived delivery delay.

### Detail Design

The Detail Design scenario explores whether accelerating a later project phase produces useful time savings or excessive technical rework.

Representative decisions and outputs include:

- Required basic-design completion before detailed design begins.
- Maximum detailed-design capacity.
- Defect-detection and correction delays.
- Detailed-design error factor.
- Completed detailed designs.
- Corrected and undetected defects.
- Resulting detailed-design quality.

```mermaid
flowchart LR
    D["Decision Variables"] --> M["Dynamic Model"]
    M --> T["Time and Cost"]
    M --> Q["Quality and Rework"]
    M --> C["Capacity and Demand"]
    T --> R["Student Reflection"]
    Q --> R
    C --> R
```

---

## 6. Documentation and Agile Delivery

The internship followed an iterative process supported by Scrum and continuous evidence gathering.

My working practices included:

- Organizing work through sprints and assigned backlog items.
- Participating in recurring team and mentoring meetings.
- Breaking dashboard work into backend, frontend, and integration tasks.
- Maintaining weekly progress and reflection reports.
- Documenting blockers and rescheduling incomplete tasks transparently.
- Using focused time blocks to manage individual development work.
- Producing research summaries and simulation definitions.
- Preparing intermediate and final presentations.
- Contributing to the final research report describing the platform and its simulation approach.

This process was especially valuable during integration. The dashboard required several rounds of repository review, branch adaptation, technical guidance, and refactoring before the data flow became complete.

---

## Technology Stack

| Area | Technologies and Concepts |
|---|---|
| Frontend | Next.js, React, JavaScript, reusable components |
| Backend | Python, Django, Django ORM, REST-style endpoints |
| Database | PostgreSQL, relational modeling |
| Data Visualization | Apache ECharts, progress indicators, time-series charts |
| Data Exchange | JSON schemas, HTTP requests, client-server integration |
| Simulation | System dynamics, stocks and flows, discrete time steps, feedback loops |
| Research Tools | Vensim model interpretation, technical literature review |
| Educational Framework | PMI knowledge areas, scenario-based learning, immediate feedback |
| Delivery Method | Scrum, sprint planning, backlog tasks, recurring reviews |
| Documentation | Weekly reports, research synthesis, scenario specifications, technical presentations |

---

## Conceptual Data Model

The documented platform organizes its educational experience through the following concepts:

| Entity | Responsibility |
|---|---|
| User | Represents the authenticated student and their profile. |
| Knowledge Area | Groups content according to a project-management competency. |
| Exercise | Presents a scenario, questions, or configurable decisions. |
| Assessment | Evaluates the student's understanding and records a result. |
| Progress Record | Tracks completion, scores, and advancement by learning area. |
| Simulation Scenario | Defines the narrative context, variables, ranges, defaults, and learning objective. |
| Simulation Run | Stores or represents a specific set of decisions and calculated outcomes. |
| Feedback | Explains the consequences of a student's decisions. |
| Achievement | Recognizes selected progress or performance milestones in the gamified layer. |

> [!NOTE]
> This is a conceptual portfolio description. The private database schema, migrations, identifiers, stored records, and internal model definitions are intentionally excluded.

---

## Research Foundations

The internship work connected OWARU with established ideas from engineering management and educational technology:

- **PMI and PMBOK:** organization of exercises around project-management competencies and trade-offs.
- **System dynamics:** representation of accumulations, rates, delays, nonlinear behavior, and feedback.
- **Sterman-style management flight simulators:** learning through repeated decisions in compressed project scenarios.
- **Concurrent engineering research:** analysis of overlap, feedback, rework, quality, and downstream consequences.
- **Experiential learning:** understanding concepts by acting, observing results, reflecting, and trying again.
- **Meaningful gamification:** connecting progress and rewards to real learning objectives rather than superficial points alone.

The final research report used these foundations to explain why simulation can expose project behaviors that are difficult to experience through lectures alone, including delayed defect discovery, accumulated work, capacity adjustment, requirement volatility, and unintended rework.

---

## Key Engineering Decisions

- **Layered web architecture:** Next.js handles the student experience, Django provides domain and simulation logic, and PostgreSQL preserves structured records.
- **REST-style integration:** frontend modules exchange input variables and calculated results with the backend through JSON.
- **Reusable interface components:** dashboard, exercise, feedback, and visualization elements follow shared presentation patterns.
- **Server-side simulation:** model calculations execute in the backend while the browser focuses on decisions and result interpretation.
- **Research-driven scenarios:** exercise variables and trade-offs originate from documented system-dynamics relationships.
- **Persistent personal progress:** the platform connects activity completion and results to each student's learning path.
- **Immediate visual feedback:** charts and indicators shorten the loop between a decision and its educational interpretation.
- **Iterative delivery:** dashboard development, integration, simulation research, and documentation were completed across successive sprints.

---

## Challenges and Lessons Learned

| Challenge | Response | Lesson |
|---|---|---|
| Understanding an existing multi-layer codebase | Reviewed models, branches, diagrams, and framework documentation | Architecture comprehension should precede implementation. |
| Work initially targeted the wrong repository structure | Adapted the implementation to the active development branch | Branch context and integration targets must be verified early. |
| Frontend-backend connection required additional schemas and framework knowledge | Used technical mentoring, isolated experiments, and iterative corrections | Stable contracts are a shared responsibility across layers. |
| Dashboard components lacked a unified visual language | Defined reusable styles and corrected inconsistent components | Consistency improves both maintainability and comprehension. |
| Research models were mathematically and causally complex | Broke them into stages, variables, stocks, flows, and feedback loops | Complex models become teachable when each decision has a clear consequence. |
| Delivery plans changed during the semester | Maintained weekly planning, documentation, and proactive communication | Transparent replanning protects progress when conditions change. |

---

## Validation and Limitations

The internship materials document internal checks of the platform, API integration, dashboard data, and expected simulation behavior. The final release demonstrated an integrated dashboard and interactive simulation experiences with visual outputs.

The work also identified important limitations:

- No formal controlled pilot with student users was completed during the internship period.
- The reports therefore do not establish a measured improvement in learning outcomes.
- Informal engagement observations are not equivalent to educational validation.
- Dynamic models simplify reality and depend on their assumptions and parameterization.
- Additional accessibility, usability, security, performance, and pedagogical testing would be required for broader institutional adoption.

> [!CAUTION]
> This case study does not claim that OWARU has been scientifically proven to outperform traditional instruction. The documented outcome is a functional educational prototype and a foundation for future empirical evaluation.

---

## Public Repository Scope

This repository is intentionally documentation-only.

It does not contain:

- OWARU application source code or compiled builds.
- Database schemas, migrations, backups, or stored user records.
- API credentials, environment files, private endpoints, or infrastructure details.
- Internal backlog identifiers, private repository history, or confidential client documentation.
- Original simulation equations, proprietary parameter sets, or unpublished model files.
- Student identifiers, personal contact details, academic records, or health information.
- Weekly reports, private research drafts, presentation source files, or mentor communications.
- OWARU logos, screenshots, illustrations, or other proprietary visual assets.

> [!IMPORTANT]
> Installation, execution, and deployment instructions are intentionally omitted because the original platform and its internal materials are not distributed through this portfolio repository.

For official product information, visit [info.owaru.app](https://info.owaru.app/).

---

## Project Status

The internship concluded with a first integrated functional version documented as including an operational student dashboard, frontend-backend communication, user and progress management, and a foundation for PMI-aligned exercises and system-dynamics simulations.

The final internship presentation demonstrated Basic Design, Customer Demand, and Detail Design simulation experiences alongside the student dashboard. The official OWARU information website continues to present the platform's exercises, immediate feedback, personalized progress, and project-management learning approach.

Current production infrastructure, private source changes, content added after December 2025, and the operational status of non-public platform areas are outside the scope of this case study.

---

## Technical Concepts Demonstrated

This experience demonstrates:

- Full-stack development in an existing collaborative codebase.
- Next.js and React interface implementation.
- Django backend development and ORM-based data access.
- PostgreSQL relational-model analysis.
- REST API and JSON-schema integration.
- Student dashboard and progress visualization.
- Apache ECharts research and application.
- Reusable interface and design-system thinking.
- Debugging across frontend, backend, and database boundaries.
- System-dynamics interpretation using stocks, flows, and feedback loops.
- Translation of technical research into interactive product requirements.
- Educational scenario and decision-variable design.
- PMI-aligned experiential learning concepts.
- Agile delivery through Scrum and sprint-based planning.
- Technical writing, research synthesis, and progress documentation.
- Clear separation of individual contribution from team-level results.

---

## Possible Improvements

Future development could include:

- Controlled pilot studies with engineering students and comparison groups.
- Pre-test and post-test instruments for measuring learning outcomes.
- Structured usability studies and accessibility audits.
- Instructor dashboards for assignments, cohorts, and learning analytics.
- Additional PMI knowledge areas such as risk, procurement, and stakeholder management.
- New lifecycle scenarios for implementation, testing, operations, and project closure.
- Collaborative simulations in which teams manage the same virtual project.
- Exportable results for classroom discussion and longitudinal analysis.
- Scenario authoring tools for instructors and subject-matter experts.
- Model versioning, parameter provenance, and reproducible simulation runs.
- Sensitivity analysis and confidence ranges for model outputs.
- Expanded narrative feedback tied to specific decisions and causal relationships.
- Adaptive difficulty based on prior performance.
- More comprehensive achievement mechanics aligned with demonstrated competence.
- Centralized API contracts and automatically generated client types.
- Automated unit, integration, end-to-end, and simulation-regression tests.
- Production observability, audit trails, and privacy-aware analytics.

---

## License

This case study is publicly available for portfolio review purposes only.

OWARU's source code, database, simulations, equations, instructional content, interface designs, visual assets, branding, research materials, configuration, and other private project resources may not be copied, modified, redistributed, sublicensed, reverse engineered, deployed, or used commercially without explicit authorization from their respective owners.

No open-source license for the OWARU platform is granted through this repository.

The narrative describing my professional experience may be referenced for recruitment or portfolio evaluation, but it does not transfer ownership of OWARU intellectual property.

> [!IMPORTANT]
> Third-party frameworks, publications, standards, libraries, images, and services remain subject to their own licenses, copyrights, and terms.

---

## Disclaimer

This repository presents my technical and academic contributions to OWARU during a professional internship. It is not the official OWARU repository, a production learning environment, an accredited training program, or an independent scientific validation of the platform's educational effectiveness.

Project-wide outcomes described here are based on the internship's final report and presentation. Individual contributions are based on my weekly work records and are intentionally separated from collaborative results.

> [!CAUTION]
> Do not use this case study as a substitute for official OWARU documentation, source-access authorization, institutional approval, educational research evidence, privacy review, security assessment, or professional project-management training.
