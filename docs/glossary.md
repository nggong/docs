---
title: Glossary
format:
  html:
    toc-depth: 3
---

<!--
Purpose: Provide a standalone glossary of shared ngGONG software terminology with linkable definitions.
Audience: This glossary is intended for project developers, reviewers, and documentation contributors.
Style: Concise, informative controls, safety, and software terminology. Note other discipline usage where it can cause confusion.
-->

*Status: Draft.*

Shared terminology for the ngGONG software document set, covering observatory operations, station control, data management,
and safety.
Controls, safety, and software meanings are preferred here; short usage notes identify meanings in other fields.
Definitions are proposed for team review.
The HLS and SIS expansions and the classification of INHIBITED as Operational Health are agreed project terms.
System names and responsibilities follow the HLS & Controls PBS with Dictionary, v1.2 (Reviewed, December 21, 2026).
Definitions summarize that scope; detailed requirements and interfaces govern implementation.

## Terms

### A {#letter-a}

#### Acknowledgement {#acknowledgement}

Operator recognition of an alarm or event indication.
Acknowledgement does not clear a protective latch or authorize [reset](#reset) or [restart](#restart).
*Software usage:* a message acknowledgement can mean receipt or acceptance; specify which.

#### Activity {#activity}

The task or operation an entity is currently performing, such as acquiring an exposure, slewing to a target, or transferring a data product.

### B {#letter-b}

#### Bypass {#bypass}

An authorized, temporary suppression or substitution of a specified protective input, output, or logic path,
with defined restrictions and compensating measures.
SIS bypass facilities are controlled, visible, and logged; HLS cannot bypass SIS enforcement (PBS 9.3 and 9.3.11).
Maintenance does not itself authorize a bypass.

### C {#letter-c}

#### Cause and Effect (C&E) {#cause-and-effect}

A controlled record mapping initiating conditions to protective actions, required response times, confirmation criteria,
and recovery conditions.

#### CIS Control {#cis-control}

A group of related cybersecurity practices defined by the Center for Internet Security (CIS) to address a common
security objective. Each Control comprises individual [CIS Safeguards](#cis-safeguard).

#### CIS Safeguard {#cis-safeguard}

An individual action or measure defined within a [CIS Control](#cis-control). The [CAP](#cap) records whether ngGONG
has selected the Safeguard and tracks implementation separately.

#### Common Services {#common-services}

Shared station-local support for identity, configuration, timing quality, observability, command records, and runtime
management (PBS 9.2.1).
Collecting or presenting information does not transfer command, orchestration, or safety authority to these services.

#### Condition {#condition}

An observed or inferred circumstance relevant to operation, such as a wind limit being exceeded, a timing reference being lost, or an interlock being active. A condition can trigger a state transition or affect a health assessment.

#### Configuration Baseline {#configuration-baseline}

An approved, identified set of software, firmware, parameters, and supporting artifacts used as the reference for
configuration and change control.
A latest file or working copy is not necessarily a baseline.

#### Continuous Integration, Continuous Deployment (CI/CD) {#ci-cd}

The practices and automation used to integrate software changes, build and test release candidates, and deploy
authorized releases. The [IVS](#ivs) provides the shared pipeline.

#### Controller {#controller}

A software component that translates authorized, bounded requests into hardware-specific actions and reports local
execution, actual state, health, and faults (PBS 9.2.5).
*Safety usage:* a safety controller executes protective logic within the SIS; qualify the controller's role.

#### Cyberinfrastructure (CI) {#cyberinfrastructure}

The combination of computing, networks, software, data systems, cybersecurity, people, and policies that enables the
observatory’s scientific mission. It spans multiple ngGONG systems, including [ITI](#iti), the [SCS](#scs), the
[OCS](#ocs), and the [DMS](#dms).

#### Cybersecurity {#cybersecurity}

The practices and measures used to protect the confidentiality, integrity, and availability of observatory systems,
networks, and data. These include preventing, detecting, responding to, and recovering from cybersecurity incidents.

#### Cybersecurity Control Allocation Plan (CAP) {#cap}

The project document that records which [CIS Safeguards](#cis-safeguard) ngGONG has selected, who implements them,
and who maintains verification evidence. It tracks implementation status, relevant documents, and open decisions.

#### Cybersecurity Implementation Plan (CIP) {#cip}

The plan describing how ngGONG applies NSO cybersecurity policies and services, assigns responsibilities, manages
risks and exceptions, and verifies cybersecurity measures. The [CAP](#cap) records the detailed allocations.

### D {#letter-d}

#### Data Management System (DMS) {#dms}

The software system responsible for managing ngGONG science data, including ingest, processing, metadata management,
storage, preservation, and access.

#### Design Requirements Document (DRD) {#drd}

A document specifying the functions, performance, interfaces, and constraints allocated to a system or subsystem.

#### Device Execution Plane {#device-execution-plane}

The SCS plane containing hardware-facing controllers and common device interfaces (PBS 9.2.5).
Controllers own device-local execution and actual hardware state; the Station Agent coordinates station workflows.

### E {#letter-e}

#### Electronic Power Distribution Unit (ePDU) {#epdu}

A rack-mounted device that distributes electrical power, supports remote switching and power cycling of individual
outlets, and reports voltage, current, power consumption, and cumulative energy use.

#### Engineering Data {#engineering-data}

Operational and diagnostic information used to assess performance, investigate faults, and support maintenance.
Examples include equipment telemetry, fault histories, configuration changes, and timing measurements.

#### Engineering Data Store {#engineering-data-store}

The shared repository for [engineering data](#engineering-data) collected from software systems and equipment
across the observatory. It supports operational monitoring, troubleshooting, and performance analysis.

### F {#letter-f}

#### Fault {#fault}

A detected abnormal condition or failure affecting an identified device or function.
Its effect on station state, activity, or health follows the defined reporting model.

### H {#letter-h}

#### Hardware Integration Testbed {#hardware-integration-testbed}

An [IVS](#ivs) environment that combines software with representative physical devices and interfaces to verify
hardware interactions, timing, and responses to faults.

#### Health {#health}

An assessment of an entity’s current ability to perform its allocated functions, including any degradation or loss of capability.

#### High Level Software (HLS) {#hls}

The project software scope, distinct from the combined High Level Software & Controls scope at PBS element 9.
Use **HLS** for High Level Software and **HLS and Controls (HLS&C)** for the combined scope.
Software interfaces with the SIS; safety enforcement remains within the SIS.

### I {#letter-i}

#### Identity {#identity}

The information that distinguishes a person, service, device, software instance, or version from others. Examples
include a station identifier, an instrument serial number, a service account name, and a software build identifier.

#### Information Technology Infrastructure (ITI) {#iti}

The ngGONG system that provides computing, storage, networking, timing, physical infrastructure, and shared services
for station operations, central operations, and allocated [DMS](#dms) needs. It includes the tools and services used
to manage, secure, and recover these resources. ITI is [PBS](#pbs) element 9.5.

#### Inhibit {#inhibit}

Blocking a specified command, transition, or function.
Distinguish this control action from the reported [INHIBITED](#inhibited) health status.

#### INHIBITED {#inhibited}

Operational Health status: required capability, conditions, permissions, dependencies or sufficiently valid inputs are
unavailable or unsatisfied, preventing the intended operation.

#### Integration and Validation System (IVS) {#ivs}

The ngGONG system that provides the [CI/CD](#ci-cd) pipeline, dedicated test hardware, software and hardware
integration testbeds, and tools for managing tests and verification evidence. IVS is [PBS](#pbs) element 9.4.

#### Interface Control Document (ICD) {#icd}

A document defining the contract between interacting systems or components.
It specifies the responsibilities and technical details needed for the participating systems or components to work together.

#### Interlock {#interlock}

Control logic that prevents or interrupts an action when specified conditions are not satisfied.
Use **safety interlock** for a function credited with hazard reduction; an operational interlock alone does not establish
safety integrity.
*Mechanical usage:* an interlock may be a physical arrangement; identify the mechanism and its function.

### J {#letter-j}

#### Jitter {#jitter}

In motion control, unwanted variation in an axis's position or velocity about its commanded or reference motion.
Use **position jitter** or **velocity jitter** and state the measurement point, reference, units, interval, frequency band,
filtering, and statistic.
*Other usage:* image or pointing motion in science; clock, phase, trigger, sampling, or execution-time variation in timing
and software; packet-delay variation in networks.

### L {#letter-l}

#### Lifecycle Status {#lifecycle-status}

The current stage or outcome of a particular item or operation as it progresses through a defined sequence. For example, a command may be accepted, executing, completed, or failed.

### M {#letter-m}

#### Managed Subsystem {#managed-subsystem}

A subsystem coordinated or supervised by another system or component.
It remains authoritative for the actual state, execution status, health, faults, readiness, capabilities, and other
information allocated to its scope.

### N {#letter-n}

#### Network Zone {#network-zone}

A group of devices or services subject to common network access and traffic rules. Communication between zones
follows approved interfaces and traffic policies.

#### NSO IT {#nso-it}

The National Solar Observatory’s information technology organization. It provides enterprise services and
cybersecurity support to ngGONG and shares responsibility for designated [ITI](#iti) services.

### O {#letter-o}

#### Observatory {#observatory}

The integrated ngGONG system that acquires, processes, preserves, and distributes solar observations. It includes the observing stations and their instruments, the central control and data systems, and the communications and supporting infrastructure needed to perform those functions.

#### Observatory Architecture Document (OAD) {#oad}

A document describing system responsibilities, functional allocations, boundaries, and interfaces within the observatory.
It provides the architectural context for requirements and design decisions across the participating systems.

#### Observatory Control System (OCS) {#ocs}

The software system responsible for coordinating and supervising the ngGONG observing network. It communicates
observatory-level operational intent, provides visibility into station status, and manages the [Engineering Data
Store](#engineering-data-store).
Each [SCS](#scs) retains responsibility for station-local coordination and execution.

#### Operating Mode {#operating-mode}

A named selection governing a controller's permitted commands or behavior, such as manual or automatic control.
Identify the controller or device model when using this term.
At station interfaces, use the defined [Operational State](#operational-state),
[Operational Activity](#operational-activity), and [Operational Health](#operational-health) fields.

#### Operational Activity {#operational-activity}

What a managed system, subsystem, or component is currently doing within its actual [Operational State](#operational-state).

#### Operational Health {#operational-health}

A capability-based assessment for the current operational context, reported separately from
[Operational State](#operational-state) and [Operational Activity](#operational-activity).
[INHIBITED](#inhibited) is an Operational Health status.

#### Operational Policy {#operational-policy}

A controlled rule or set of rules governing operational decisions and responses within the allocated scope of a system,
subsystem, or component.
Operational policies define the conditions under which activities may start, continue, change, or stop.

#### Operational State {#operational-state}

The current [state](#state) of a system, subsystem, or component within its defined operational state model.

#### Operationally Significant {#operationally-significant}

Describes information, behavior, or a condition whose loss, delay, corruption, incompatibility, or incorrect
interpretation could materially affect observation execution, readiness, safety-related decisions, fault diagnosis or
recovery, data quality, operator awareness, or the ability to trace commands and their outcomes.

#### Operations Concept Document (OCD) {#ocd}

A document describing how the observatory is intended to operate, including operational scenarios and nominal and
off-nominal behavior.
It provides operational context for requirements, architecture, and detailed policies and workflows.

#### Out-of-Band Management {#out-of-band-management}

A management path that allows authorized personnel to diagnose or recover equipment when its normal operational
interface is unavailable. Examples include independent console access and remote power control.

### P {#letter-p}

#### Permissive / Permit {#permit}

A **permissive** is a condition required for an action; a **permit** is authorization for a defined action or capability.
In the safety interface, the [SIS](#sis) issues safety permits.
A permit allows an action but does not command it or establish permission for a different action.

#### Precision Time Protocol (PTP) {#ptp}

The protocol used to synchronize clocks across a station network. [ITI](#iti) distributes GPS-referenced time, and
the [SCS](#scs) monitors timing quality so consumers can assess the validity of timestamps.

#### Product Breakdown Structure (PBS) {#pbs}

A hierarchical decomposition of the products that make up the observatory. The accompanying PBS dictionary describes
each product’s purpose, scope, and interfaces.

### R {#letter-r}

#### Reset {#reset}

An authorized action clearing an eligible protective latch after its defined prerequisites are satisfied.
Reset does not itself initiate [restart](#restart) or resume operation.

#### Reset Eligibility {#reset-eligibility}

An indication that the defined prerequisites for evaluating a [reset](#reset) are satisfied.
Prefer this term to the ambiguous **reset-permissive**; it does not command reset or authorize resumed operation.

#### Restart / Resume {#restart}

Beginning operation again or continuing an interrupted operation after the required conditions and permissions are met.
This is separate from acknowledgement and clearing a latch by reset.

#### Ringing {#ringing}

An oscillatory response following a command change, transition, or disturbance.
Use **servo ringing** or **structural ring-down** for motion, and state amplitude, frequency, and decay or settling criteria.
*Other usage:* voltage or current oscillation in electrical systems; processing ripples near signal or image edges.
Ringing can contribute to [jitter](#jitter), but the terms describe different measurements.

### S {#letter-s}

#### Safe State {#safe-state}

A specified equipment condition that controls a defined hazard.
Identify the equipment, hazard, and required condition.
A `SAFE` label, safe-park position, or protective stow action needs explicit criteria; it does not establish that the whole
station is safe to operate or maintain.

#### Safety Instrumented Function (SIF) {#sif}

A specified protective function implemented through sensing, logic, and final elements.
Its requirements define the initiating conditions, protective action, [safe state](#safe-state), response time,
and integrity target.
The term alone does not establish achieved safety performance.

#### Safety Interlock System (SIS) {#sis}

The independent hardware safety system that evaluates safety inputs, determines permits and inhibits, and enforces
protective actions for people and equipment (PBS 9.3).
HLS uses the defined SIS interface for status, command gating, and recovery; it cannot override, bypass, or replace SIS enforcement.
Shared network transport is a conditional design option, not the default safety architecture.
*Other usage:* some references use Safety Instrumented System; ngGONG uses **Safety Interlock System**.

#### Science Data Plane {#science-data-plane}

The SCS plane for science-data acquisition, buffering, validation, local processing, storage, packaging, and transfer
(PBS 9.2.6).
It reports its own readiness and execution status; it does not own station-level observing decisions.
Bulk science-data transport is separated from control and supervisory telemetry paths.

#### Science Data System {#science-data-system}

The station-local system responsible for science-data functions within the Science Data Plane (PBS 9.2.6).
Distinguish this station scope from the broader [Data Management System](#dms).

#### Science Requirements Document (SRD) {#srd}

A document specifying the science drivers, performance requirements, and science-data-product requirements for ngGONG.
It provides the science basis for requirements allocated to the observatory's systems.

#### Site {#site}

The geographic location and host environment where a [station](#station) is installed. A site includes local
conditions and available services such as power and communications.

#### Software Integration Testbed {#software-integration-testbed}

An [IVS](#ivs) environment that runs integrated software against simulated devices and interfaces. It supports repeatable
end-to-end tests on representative computing and network infrastructure.

#### State {#state}

A discrete condition of an entity within a defined model. The model specifies the allowed states, what each state means, and the rules for moving between them.

#### State Coordination Plane {#state-coordination-plane}

The SCS communication plane distributing state, events, telemetry, bounded requests and responses, and timing-related
coordination information (PBS 9.2.4).
It transports information; the Station Agent and contributing components retain their allocated authority.

#### Station {#station}

The observing facility at one of the ngGONG sites, including its building, instrumentation, and support equipment.

#### Station Agent {#station-agent}

The single logical station-level orchestration authority within the [SCS](#scs) (PBS 9.2.2).
It validates high-level requests, coordinates workflows, determines station-level command results, and derives station status.
Controllers execute hardware actions, the Science Data Plane handles science data, and the SIS enforces safety.
The role does not require one software process.

#### Station Autonomy {#station-autonomy}

The ability of the [SCS](#scs) to manage routine station operations without continuous direction from the
[OCS](#ocs). Autonomous operation is the norm, regardless of communications availability. The OCS may
redirect station activities as needed, but such intervention is exceptional. Local conditions,
[operational policy](#operational-policy), available resources, and [SIS](#sis) permits determine whether
observations continue, are limited, or stop.

#### Station Control System (SCS) {#scs}

The complete station-level software system for autonomous station operation (PBS 9.2).
It includes the Station Agent, Common Services, and four planes: Supervisory Control, State Coordination,
Device Execution, and Science Data.
Station-local orchestration and execution remain within the SCS; safety enforcement remains with the SIS.

#### Station Zero {#station-zero}

The Boulder engineering test station used for physical integration and observing trials. It is a deployment target for the
[IVS](#ivs) and is separate from the dedicated IVS testbeds. It is not part of the six-station operational network that
delivers science data to the community.

#### Status {#status}

A description of an entity’s current condition based on one or more reported or derived values.

The Canonical SCS Operational Status consists of [Operational State](#operational-state), [Activity](#activity),
and [Health](#health).

#### Supervisory Control Plane {#supervisory-control-plane}

The SCS external interface for high-level requests, status queries, observability export, and authorized engineering access
(PBS 9.2.3).
Requests are handled through the Station Agent; this plane does not directly execute real-time hardware control.

### T {#letter-t}

#### Target / Setpoint {#target}

A **target** is the desired value or position a system is directed to attain or maintain.
A **requested target** is the value submitted to the receiving system.
An **accepted target** is the value that system has agreed to use.
A **setpoint** is the reference value a controller uses to regulate a controlled quantity.

#### Trip {#trip}

A protective action initiated by a demand to bring or keep equipment in a defined [safe state](#safe-state).
Distinguish the action from its retained indication and the reported station status.

### W {#letter-w}

#### WAN Failover {#wan-failover}

The automatic transfer of monitoring, authorized operational control, and engineering access from the primary fiber
wide area network (WAN) connection to the secondary wireless connection when the primary link fails. Bulk science
transfers wait for the primary link to return.
