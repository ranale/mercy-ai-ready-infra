# Core Concept Design
## Mercy AI Infrastructure Enhancement for AI Transformation

---

## 1. Executive Summary

Mercy AI Infrastructure Enhancement defines how Mercy Health and Microsoft will address the infrastructure friction that has limited Mercy's ability to access Azure features, capabilities, and capacity in the regions where its workloads run, as well as the reactive escalation and workaround processes Mercy has had to rely on to obtain them. Its purpose is to ensure infrastructure readiness accelerates, rather than constrains, Mercy's AI transformation goals.

Mercy has built a significant and capable Azure-based infrastructure, anchored on a mature Intelligent Data Platform with Azure Databricks as the primary enterprise data engine. The goal here is not to replace what works, but to enhance the foundation so it can grow with Mercy's accelerating AI transformation ambitions.

The proposed scope is organized around five integrated components: a multi-region Azure deployment model, a Databricks hosting strategy aligned to that model, a phased execution roadmap, an ongoing Mercy-Microsoft demand and capacity management process, and a proactive product group alignment model that gives Mercy early visibility into Microsoft's feature roadmap. Together, these components are designed to create a reinforcing operating model that improves regional flexibility, strengthens platform resilience, and aligns delivery capacity with business demand, so infrastructure can scale with Mercy's AI ambitions instead of slowing them. Critically, this initiative establishes a durable regional decision and governance model, not a one-time region selection, so Mercy can make and sustain well-informed infrastructure decisions as the platform and business needs continue to evolve.

This document is intentionally strategic and non-technical. It establishes the high-level what and why, with explicit grounding in Microsoft Cloud Adoption Framework and Azure landing zone guidance. It does not prescribe implementation patterns; those decisions are deferred to the companion architecture design.

Microsoft's role in this effort is explicit and collaborative: Microsoft serves as platform provider and embedded strategic advisor, working alongside Mercy teams as subject matter experts and capability accelerators. Microsoft does not own delivery execution for Mercy.

Mercy owns and is accountable for infrastructure strategy and execution, including design, implementation, operations, support, and organizational alignment across the enterprise. The operating model is intentionally integrated, with Microsoft supporting Mercy's infrastructure team as part of a shared working model rather than as a separate silo.

Microsoft's effectiveness in this effort will be measured by how well Mercy's internal team is enabled to lead, execute, and sustain the platform over time.

Expected benefits stated broadly are:
- Consistent access to platform features and capabilities across regions
- Improved resiliency and operational support posture
- Better capacity planning alignment
- Proactive roadmap visibility
- Reduced execution friction for AI-enabled initiatives

Specific targets, measures, and thresholds will be defined and approved in subsequent architecture and execution planning work.

## 2. Strategic Context and Drivers

### 2.1 Current Context

Mercy is one of the largest not-for-profit health systems in the United States, serving communities across Missouri, Arkansas, Oklahoma, and Kansas through more than 50 hospitals and managed facilities and over a thousand physician practices and outpatient sites. Its scale, combined with a clear board-level commitment to AI-enabled care, makes infrastructure readiness a strategic concern rather than a purely operational one.

Mercy's transformation is anchored by Strategy 2030, an enterprise ambition to deliver care that is personalized, predictive, proactive, routed through the appropriate channel, and available in near real time. Realizing that vision depends on embedding AI and automation directly into clinical and operational workflows at scale. A representative example is Mercy's enterprise initiative to build an agentic automation capability that depends on hosted AI services, data, and integration capabilities being available where and when Mercy needs them.

Underpinning these ambitions is a mature and capable Azure foundation: an Intelligent Data Platform with Azure Databricks as the primary enterprise data engine, complemented by a growing portfolio of production AI model deployments and surrounding data services. This platform already supports demanding production workloads (including time-sensitive data processing with morning availability commitments) and represents significant, well-executed investment.

At the same time, Mercy has experienced sustained infrastructure friction that places this foundation under pressure. Access to Azure features, capabilities, and capacity has not been consistent across the regions where Mercy's workloads run, and obtaining what is needed has too often depended on reactive escalations and manual workarounds. These constraints have been most acute in the regions hosting Mercy's most critical data assets, and they create real risk as AI-driven demand accelerates.

The drivers behind this initiative are therefore twofold and mutually reinforcing: the accumulated friction of the current state, and the board-level urgency of Mercy's AI transformation ambitions. Together, they make a durable, well-governed approach to regional infrastructure decisions a present priority rather than a future consideration.

This work builds on an established, collaborative relationship between Mercy and Microsoft, including ongoing joint engagement on capacity and platform needs. This Core Concept Design formalizes and extends that collaboration into a shared, forward-looking model for how Mercy's infrastructure foundation will evolve.

### 2.2 Anchor Workload and Why It Matters

The anchor workload for this initiative is Mercy's Azure-based Intelligent Data Platform (IDP) — the environment that provides end-to-end integration and analytics of enterprise data across its lifecycle. The IDP is where Mercy's most critical data assets are consolidated, governed, and made available to the analytics, machine learning, and AI workloads that depend on them. It is, in effect, the data foundation on which Mercy's digital strategy is built.

The IDP matters because nearly every ambition in Mercy's transformation traces back to it. Predictive models, near-real-time decision support, and the agentic automation work emerging across the enterprise all draw on data that the IDP integrates and serves. It brings together a broad set of Azure data, analytics, integration, and governance capabilities (with Azure Databricks as the primary enterprise data engine) into a single, cohesive platform. When the IDP is healthy and responsive, downstream AI initiatives can move quickly; when it is constrained, those same initiatives stall.

The IDP also runs under real operational pressure. It supports demanding production workloads, including time-sensitive data processing that must complete overnight to meet morning availability commitments for the clinicians and operations teams who depend on it. These are not best-effort workloads; they carry concrete service expectations where delays have direct business impact.

This combination of criticality, operational sensitivity, and concentration of essential data is why the IDP is the right anchor for this work. It is also where Mercy has felt infrastructure friction most acutely, as the regions hosting these assets have been subject to inconsistent capacity and feature availability. Using the IDP as a primary reference point ensures the most consequential workload is well understood and accounted for, while establishing a pattern that generalizes to the broader platform. The IDP is an anchor, not a boundary: it grounds the approach in a real, high-stakes workload, but the infrastructure model is intended to serve Mercy's full estate and must not be optimized for the IDP at the expense of other workloads.

## 3. Problem Statement

At its core, the problem this initiative addresses is simple to state and consequential to solve: Mercy cannot consistently obtain the Azure capacity and capabilities it needs, in the regions where its workloads run, at the time its business requires them. The result is that infrastructure availability — rather than strategy, funding, or talent — too often sets the pace of Mercy's AI transformation.

This overarching problem is the sum of three distinct but related challenges, each experienced differently and each requiring a different remedy:

- **Capacity availability.** The compute capacity Mercy needs is not always available in the desired region at the moment it is requested, forcing delays, compromises, or placement in less preferred regions.
- **Service and feature availability.** Azure services and features reach different regions at different times. Capacity being present in a region does not guarantee the needed capability is also present, and these two gaps have different root causes and different solutions.
- **Process friction.** Even when capacity and capabilities can ultimately be secured, doing so has too often depended on reactive escalations and manual workarounds. The effort and unpredictability of that process is itself a source of friction, independent of the underlying shortfall.

These challenges are felt most acutely in the regions that host Mercy's most critical workloads, including the IDP, where the concentration of essential data raises the stakes of any constraint. They have persisted over an extended period, and their impact grows as AI-driven demand accelerates and as more of Mercy's care and operating model comes to depend on responsive infrastructure.

Left unaddressed, this friction does more than slow individual projects. It erodes confidence in the platform as the durable foundation for Mercy's digital strategy and diverts Mercy's teams toward managing scarcity instead of advancing transformation. The purpose of this initiative is therefore threefold:

- **Establish a deliberate, well-governed operating model** that replaces the current reactive, friction-laden state, so that capacity and capability are planned, anticipated, and reliably available where Mercy needs them.
- **Assess and, where warranted, refactor Mercy's current Azure infrastructure** to optimize for capacity and feature availability across the regions where Mercy's workloads run.
- **Manage the cost of the additional infrastructure or infrastructure changes** that this optimization may require, so that improved availability is achieved in a financially disciplined and sustainable way.

## 4. Design Principles (Non-Negotiable)

The following principles are durable constraints that every downstream architecture, roadmap, and operational decision must honor. They are not aspirations to be traded away under schedule or cost pressure; where a proposed design conflicts with a principle, the design must change.

- **Enhance, don't replace.** Mercy has made significant, well-executed investment in its Azure foundation, with Azure Databricks as the primary enterprise data engine. This initiative builds on and strengthens what already works rather than displacing it.
- **Proactive, planned capacity over reactive escalation.** Capacity and capability must be forecast, planned, and secured ahead of demand. Reliance on reactive escalations and manual workarounds is treated as a failure mode to be designed out, not a normal operating mode.
- **Capacity and capability are distinct concerns.** The availability of compute capacity and the availability of Azure services and features in a region are different problems with different root causes. Each must be planned for, tracked, and governed on its own terms.
- **Financial discipline in every decision.** Improved availability and resilience must be pursued in a cost-aware, sustainable way. The cost of additional infrastructure or infrastructure change is an explicit input to every decision, not an afterthought.
- **Durable regional governance, not a one-time decision.** This initiative establishes a repeatable model for making and revisiting regional infrastructure decisions as the platform and business evolve, rather than selecting a region once and treating the matter as settled.
- **Security, compliance, and data protection are foundational.** Protected health information and other sensitive data are safeguarded by design. This includes United States data residency, compliance with HIPAA and applicable healthcare regulations, private networking and private access to services, and encryption of data in transit and at rest. These are baseline requirements, not configurable trade-offs.
- **Resilience and operational continuity for critical workloads.** Critical workloads, including time-sensitive processing with morning availability commitments, must be designed for continuity. Availability and recoverability expectations are explicit and verifiable.
- **Aligned to established cloud guidance.** Architecture and operating decisions are grounded in the Microsoft Cloud Adoption Framework and Azure landing zone guidance, so Mercy benefits from proven enterprise patterns rather than bespoke, hard-to-sustain designs.
- **Serve the full estate.** The IDP is a primary reference point, but the infrastructure model is designed to serve Mercy's full workload portfolio. No single workload is optimized at the expense of others.

## 5. Initiative Definition and Scope

### 5.1 What This Initiative Is

This initiative is a coordinated infrastructure enhancement program that brings together people, process, and platform changes to give Mercy reliable, well-governed access to the Azure capacity and capabilities its workloads require. It is deliberately broader than a one-time technical change: it pairs improvements to the underlying platform with the operating processes and decision-making model needed to sustain them over time.

The program is organized around five integrated components:

- **Multi-region Azure deployment model.** A defined approach to how and where Mercy's workloads are placed across Azure regions to improve capacity and feature availability. This includes assessing Mercy's current infrastructure footprint and, where warranted, refactoring placement to better align with where capacity and capabilities are reliably available.
- **Databricks hosting strategy aligned to that model.** A hosting approach for Azure Databricks, Mercy's primary enterprise data engine, that fits coherently within the multi-region deployment model, so the most critical data workloads are placed and operated deliberately rather than by legacy default.
- **Phased execution roadmap.** A sequenced plan that moves Mercy from the current state to the target state through defined phases and milestones, so change is delivered in manageable, verifiable increments rather than as a single disruptive event.
- **Ongoing Mercy–Microsoft demand and capacity management process.** A durable, proactive process in which Mercy forecasts demand and Microsoft helps plan and secure capacity ahead of need, replacing reactive escalation. Cost visibility and financial discipline are built into this process, so the cost of additional infrastructure or change is understood and managed as decisions are made.
- **Proactive product group alignment model.** A working model that gives Mercy early, structured visibility into Microsoft's feature and service roadmap, so Mercy can plan around when capabilities will be available in the regions it depends on.

Together, these components form a reinforcing operating model rather than a set of independent workstreams: better regional placement, a coherent Databricks strategy, a disciplined roadmap, proactive capacity management, and roadmap visibility each strengthen the others.

### 5.2 What This Initiative Is Not

Setting clear boundaries is as important as defining scope. To keep the initiative focused and to manage expectations, the following are explicitly out of scope:

- **Not a rip-and-replace of the existing platform.** This initiative enhances Mercy's current Azure-based IDP and surrounding investments. It does not re-platform or rebuild what already works.
- **Not a cloud-provider migration or multi-cloud program.** The scope is improving Mercy's Azure foundation. It does not move workloads to a different cloud provider or introduce a multi-cloud strategy.
- **Not Microsoft taking over delivery.** Microsoft acts as platform provider and embedded advisor; Mercy retains ownership and accountability for design, execution, and operations. This initiative does not transfer delivery responsibility to Microsoft.
- **Not a one-time region selection.** The initiative establishes a durable, repeatable model for regional decisions. It is not a single decision about which region to use, made once and treated as final.
- **Not an application or workload modernization program.** The focus is infrastructure capacity, availability, and the operating model around them. Modernization or refactoring of applications and workloads is out of scope, except where infrastructure placement changes make limited adjustments unavoidable.
- **Not a blank-check capacity guarantee.** Reliable, planned capacity is the goal, pursued within a cost-aware and financially disciplined model. This initiative does not promise unlimited capacity or open-ended spend.

## 6. Conceptual Approach

### 6.1 Purpose

The purpose of this section is to provide a non-technical, conceptual view of how the initiative's components fit together as a coherent whole. It gives business and technical stakeholders a shared mental model of the approach before any implementation detail is introduced — describing what each part contributes and how the parts reinforce one another. It does not prescribe specific technologies, configurations, or architectural patterns; those decisions are deferred to the companion architecture design, which translates this conceptual approach into concrete, implementable design.

### 6.2 Solution Components

The five components are intentionally interdependent; their value comes from how they reinforce one another, not from any single one in isolation.

The **multi-region deployment model** sits at the center of the approach. It establishes where Mercy's workloads run and why, and most of the other components either feed it or follow from it. The **Databricks hosting strategy** follows directly from the deployment model: because Databricks is the primary enterprise data engine, its placement is governed by the same regional logic rather than by legacy default, so the most critical data workloads inherit the deliberate placement decisions made at the model level.

Two components feed the deployment model with the information it needs to be sound. The **product group alignment model** provides forward visibility into when Azure features and services will be available in specific regions, so placement decisions account for capability availability rather than reacting to it after the fact. The **demand and capacity management process** supplies the other half of the picture: a forward view of what Mercy will need and when, matched against where capacity can be reliably secured. Together, these two inputs turn regional placement from a point-in-time guess into a continuously informed decision.

The **phased execution roadmap** sequences how all of this is put into effect. Rather than attempting change all at once, it orders the work into manageable increments, so insights from early phases — including what capacity management and roadmap visibility reveal — can refine the phases that follow.

Finally, the relationships run in both directions. As the demand and capacity process surfaces new constraints, or the product group alignment model reveals roadmap shifts, the deployment model and execution roadmap adjust accordingly. This feedback loop is what makes the approach durable: it is designed to keep producing sound decisions as conditions change, rather than to deliver a single fixed outcome.

### 6.3 Relationship to Architecture Design

This Core Concept Design and the companion architecture design serve different but connected purposes. This document defines the *what* and the *why*: the problem, the principles, the scope, and the conceptual approach. The architecture design defines the *how*: the concrete, implementable decisions that realize this approach. Keeping the two separate allows business and technical stakeholders to align on intent and boundaries before implementation detail is debated.

Accordingly, a number of decisions are deliberately deferred to the architecture design rather than being absent from this initiative. These include, among others:

- Specific Azure region selections and the multi-region topology
- Network design, including connectivity, private access, and traffic patterns
- Identity and access management design
- Capacity sizing, scaling approach, and resource configuration
- Disaster recovery, resilience, and availability mechanisms
- Detailed Databricks hosting and configuration patterns

The architecture design does not have free rein over these decisions. It must honor the principles in Section 4, remain within the scope and boundaries defined in Section 5, and preserve the component relationships described in this section. In this way, the architecture design translates the conceptual approach into a buildable design while staying faithful to the intent established here.

## 7. Governance and Control Model

### 7.1 Core Governance Model

Governance exists to ensure that infrastructure decisions are made deliberately, by the right parties, on a sound and current basis — and that they can be revisited as conditions change. This section defines the governance principles for the initiative; how they are put into practice day to day is described in the operating model (Section 8).

- **Decision rights.** Mercy holds authority over its infrastructure strategy and the decisions that flow from it, including regional placement, capacity commitments, and acceptance of changes. Microsoft contributes expertise, data, and recommendations as platform provider and embedded advisor, but does not make these decisions on Mercy's behalf. For each significant decision type, the model makes clear who is accountable, who is consulted, and who is informed.
- **Regional decision governance.** Decisions about where workloads run are governed as a durable, repeatable practice rather than as one-time choices. Region placement is made against defined criteria, including capacity availability, feature and service availability, resilience needs, and cost, and is formally revisited as those factors evolve, so the regional footprint remains intentional over time.
- **Demand and capacity governance.** Forecasting future demand and planning capacity against it is a governed activity with clear ownership on both sides: Mercy is accountable for articulating demand, and the joint model is accountable for translating that demand into planned, secured capacity ahead of need. Governance ensures this happens proactively rather than through reactive escalation.
- **Roadmap-alignment governance.** Forward visibility into Microsoft's feature and service roadmap is governed so that it produces action, not just awareness. The model defines how roadmap signals are reviewed and factored into regional and capacity decisions, so Mercy can plan around capability availability deliberately.
- **Change and exception handling.** Because no model anticipates every situation, governance defines how deviations from the agreed approach are raised, evaluated, and approved. Exceptions are handled as deliberate, documented decisions with clear ownership, rather than as ad hoc workarounds, preserving the integrity of the model over time.

### 7.2 Compliance and Operational Posture

Where Section 4 establishes security and compliance as non-negotiable principles, this section describes the posture the initiative maintains to uphold them as the platform evolves.

- **Compliance and data protection posture.** Protected health information and other sensitive data remain safeguarded throughout the program and the changes it introduces over time. Wherever such data is present, United States data residency, compliance with HIPAA and applicable healthcare regulations, private networking and private access to services, and encryption of data in transit and at rest are treated as constant requirements, preserved as workloads are placed, moved, or scaled across regions, not revisited as optional trade-offs. Controls are matched to data sensitivity: designated non-production and experimental environments are governed to exclude protected health information and other sensitive data, so pre-production work can proceed without exposing regulated data.
- **Operational continuity and resilience posture.** Critical workloads, including time-sensitive processing with morning availability commitments, are expected to maintain continuity as the program progresses. The work is conducted so that successive improvements to the platform do not put existing service commitments at risk; availability and recoverability expectations remain explicit and are protected as regional and capacity decisions are made.
- **Shared-responsibility posture.** Compliance and operational outcomes rest on a clear division of responsibility. Microsoft is accountable for the security, compliance, and resilience of the underlying Azure platform and for advising on its correct use; Mercy is accountable for how the platform is configured, operated, and governed in line with its obligations. Neither party's responsibilities are assumed by the other, and the boundary between them is made explicit.
- **Cost and financial-control posture.** Financial discipline is treated as an ongoing operational responsibility, not a one-time budgeting exercise. Cost visibility is maintained as decisions are made, so that improvements to availability and resilience are pursued in a transparent, accountable, and sustainable way.

## 8. Operating Model and Ownership

### 8.1 Ownership Posture

Ownership of this program rests firmly and intentionally with Mercy, and that is a strength of the model. By owning and leading the infrastructure strategy and its execution end to end (including design, implementation, operations, and ongoing support) Mercy stays in control of its own future, able to set direction, priorities, and the pace of change in service of its goals rather than someone else's. Decisions about direction, priorities, and acceptance of changes are Mercy's to make.

Microsoft's role is to provide the Azure platform and to act as an embedded strategic advisor and subject matter expert alongside Mercy's teams. Microsoft contributes expertise, data, recommendations, and capacity-planning support, but does not own or run delivery on Mercy's behalf. The relationship is one of enablement, not substitution.

The working model is intentionally integrated. Microsoft works as part of Mercy's extended team rather than as a separate, arms-length vendor engagement, with shared visibility and a common view of priorities and progress. This integration is what allows Microsoft's expertise to accelerate Mercy's work without diluting Mercy's ownership of it.

Within this model, Mercy retains ownership of its data and of the compliance and operational obligations that come with it. Responsibility for how the platform is configured, operated, and governed in line with Mercy's regulatory commitments stays with Mercy, consistent with the shared-responsibility posture described in Section 7.

### 8.2 Delivery Model Definition

The delivery model describes how Mercy and Microsoft work together to carry out the program. The specifics (detailed roles, named forums, cadences, and procedures) will be defined in a subsequent operating document; what follows establishes the shape of the model, not its operational detail.

Work is organized as joint Mercy–Microsoft working teams rather than as separate, hand-off-driven efforts. Mercy leads and directs the work; Microsoft contributes alongside Mercy's teams, bringing platform expertise, subject matter experts, and capacity-planning support to the areas where it adds the most value. The intent is a single, integrated effort with shared visibility into priorities and progress.

At the center of the model is a proactive demand and capacity management loop: Mercy forecasts upcoming demand, that demand is translated into a capacity plan, and capacity is planned and secured ahead of need. This forecast-plan-secure rhythm is what replaces reactive escalation, and it recurs continuously rather than being a one-time exercise.

Responsibilities are allocated across the program's components so that each has clear ownership with Mercy accountable for direction and decisions, and Microsoft accountable for advice, platform support, and helping turn plans into secured capacity and capability. Regular working rhythms, such as planning loops and reviews, keep the parties aligned and surface issues early.

When issues or exceptions do arise, the model provides a defined path to raise and resolve them deliberately, so that problems are handled as managed decisions rather than as the ad hoc workarounds that characterized the prior state.

### 8.3 Capability Evolution

The operating model is expected to mature over time rather than remain fixed. As the program takes hold, practices that begin as deliberate, planned routines are intended to become the normal way of working — shifting Mercy from the reactive, escalation-driven posture of the prior state to a proactive one in which capacity and capability needs are anticipated and met ahead of demand.

The model is also designed to evolve as conditions change. Azure capabilities advance, Mercy's AI-driven demand grows and shifts, and business priorities change over time; the approach is built to adapt to these movements rather than to assume a static target. What "good" looks like is expected to be refined as Mercy learns from operating the model.

This evolution is driven by a continuous feedback loop that draws on three perspectives: Mercy's core infrastructure team, which sees how the platform performs in practice; Mercy's internal customers and stakeholders, who experience whether the platform meets their needs; and Microsoft, which brings visibility into platform direction and broader patterns. Input from all three is used to refine the operating model, the planning rhythm, and the decisions that flow from them, so the program improves continuously rather than settling around its initial design.

## 9. Wrap-Up and Path Forward

### 9.1 Objective of This Document

This document is Part 1 of a two-part deliverable. It establishes the Core Concept (a shared understanding of the what and the why, namely the problem, the principles, the scope, and the conceptual approach) that frames Mercy's infrastructure enhancement program. The companion architecture design is Part 2, which provides the next level of detail; the two are submitted together.

With the conceptual foundation set out here, Part 1 is complete and provides the guidance and guardrails that Part 2 carries forward. Read together, the two parts move from shared intent to implementable design as a single, coherent proposal.

### 9.2 Follow-On Work

Beyond this Core Concept (Part 1) and the companion architecture design (Part 2), several streams of work follow naturally to put the program into effect. They are noted here so that the path from concept to operation is clear, even though their detail lives outside this deliverable.

- **Detailed operating model.** Building on the delivery model in Section 8, follow-on work will establish the operational specifics needed to run the program day to day (named roles and responsibilities, working forums, cadences, and escalation procedures) captured in a subsequent document so those who were not part of building the model share a common understanding of how it works.
- **Roadmap execution.** Carrying out the phased changes described conceptually here, including regional placement adjustments and the aligned Databricks hosting changes, as sequenced work with defined milestones.
- **Standing up demand and capacity management.** Operationalizing the forecast-plan-secure loop as a recurring practice, including the supporting tooling, inputs, and working rhythm between Mercy and Microsoft.
- **Cost modeling and financial planning.** Developing the detailed cost models and budgets for the infrastructure changes the program introduces, consistent with the financial-discipline principle established here.
- **Region-specific decisions.** Making and revisiting individual regional decisions over time through the governance model defined in Section 7, as demand, capacity, and roadmap conditions evolve.
- **Continuous model evolution.** Sustaining the feedback loop described in Section 8.3 so the operating model is refined over time rather than treated as a one-time output.
