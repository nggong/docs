---
title: Glossary
format:
  html:
    toc-depth: 3
---

<!--
Purpose: Provide a standalone glossary of shared ngGONG software terminology with linkable definitions.
Audience: This glossary is intended for project developers, reviewers, and documentation contributors.
Style: Informative reference terminology. Use precise definitions of functional roles and preserve authority boundaries.
-->

*Status: Draft.*

Shared terminology for the ngGONG software document set, covering observatory operations, station control, data management,
and safety.
System definitions describe functional responsibilities; detailed allocations are established by the applicable
requirements and interfaces.

## Terms

### A {#letter-a}

#### Acknowledgement {#acknowledgement}

Confirmation that a message, alarm, or request has been received or recognized.
It does not indicate completion of an action or authorize [reset](#reset) or restart.

#### Activity {#activity}

The task or operation an entity is currently performing, such as acquiring an exposure, slewing to a target, or transferring a data product.

### B {#letter-b}

#### Bypass {#bypass}

An authorized suspension or substitution of a defined protective input, output, or logic path, subject to specified
restrictions and compensating measures.

### C {#letter-c}

#### Cause and Effect (C&E) {#cause-and-effect}

The controlled definition linking initiating conditions to protective actions, response times, confirmation criteria,
and recovery conditions.

#### CIS Control {#cis-control}

A group of related cybersecurity practices defined by the Center for Internet Security (CIS) to address a common
security objective. Each Control comprises individual [CIS Safeguards](#cis-safeguard).

#### CIS Safeguard {#cis-safeguard}

An individual action or measure defined within a [CIS Control](#cis-control). The [CAP](#cap) records whether ngGONG
has selected the Safeguard and tracks implementation separately.

#### Condition {#condition}

An observed or inferred circumstance relevant to operation, such as a wind limit being exceeded, a timing reference being lost, or an interlock being active. A condition can trigger a state transition or affect a health assessment.

#### Configuration Baseline {#configuration-baseline}

An approved, identified set of software, firmware, parameters, and supporting artifacts used as the reference for
deployment and change control.

#### Continuous Integration, Continuous Deployment (CI/CD) {#ci-cd}

The practices and automation used to integrate software changes, build and test release candidates, and deploy
authorized releases. The [IVS](#ivs) provides the shared pipeline.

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

### H {#letter-h}

#### Hardware Integration Testbed {#hardware-integration-testbed}

An [IVS](#ivs) environment that combines software with representative physical devices and interfaces to verify
hardware interactions, timing, and responses to faults.

#### Health {#health}

An assessment of an entity’s current ability to perform its allocated functions, including any degradation or loss of capability.

#### High Level Software and Controls (HLS) {#hls}

The group of ngGONG systems under [PBS](#pbs) element 9 that provides observatory supervision, station control,
safety interlocks, integration and validation, and shared infrastructure.

### I {#letter-i}

#### Identity {#identity}

The information that distinguishes a person, service, device, software instance, or version from others. Examples
include a station identifier, an instrument serial number, a service account name, and a software build identifier.

#### Information Technology Infrastructure (ITI) {#iti}

The ngGONG system that provides computing, storage, networking, timing, physical infrastructure, and shared services
for station operations, central operations, and allocated [DMS](#dms) needs. It includes the tools and services used
to manage, secure, and recover these resources. ITI is [PBS](#pbs) element 9.5.

#### Integration and Validation System (IVS) {#ivs}

The ngGONG system that provides the [CI/CD](#ci-cd) pipeline, dedicated test hardware, software and hardware
integration testbeds, and tools for managing tests and verification evidence. IVS is [PBS](#pbs) element 9.4.

#### Interface Control Document (ICD) {#icd}

A document defining the contract between interacting systems or components.
It specifies the responsibilities and technical details needed for the participating systems or components to work together.

#### Interlock {#interlock}

Logic or a mechanism that prevents or interrupts an action when specified conditions are not satisfied.
Its responsibilities and authority are established by the applicable requirements.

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

The selected or authorized context governing an entity's permitted behavior, such as normal operation, test, or maintenance.
Mode is distinct from [state](#state), [activity](#activity), and [health](#health).

#### Operational Activity {#operational-activity}

The high-level [activity](#activity) reported for a system, subsystem, or component.

#### Operational Health {#operational-health}

The [health](#health) reported for a system, subsystem, or component under current operating conditions.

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

A defined condition or authorization required for an action to start or continue.
It allows the action but does not command it.

#### Precision Time Protocol (PTP) {#ptp}

The protocol used to synchronize clocks across a station network. [ITI](#iti) distributes GPS-referenced time, and
the [SCS](#scs) monitors timing quality so consumers can assess the validity of timestamps.

#### Product Breakdown Structure (PBS) {#pbs}

A hierarchical decomposition of the products that make up the observatory. The accompanying PBS dictionary describes
each product’s purpose, scope, and interfaces.

### R {#letter-r}

#### Reset {#reset}

An authorized action that clears a retained protective condition after defined prerequisites are satisfied.
Reset does not itself initiate operational restart.

### S {#letter-s}

#### Safe State {#safe-state}

A defined condition that controls a specified hazard.
It does not imply that the entire station is safe for operation or maintenance.

#### Safety Instrumented Function (SIF) {#sif}

A protective function with defined initiating conditions, protective actions, [safe state](#safe-state), response time,
and integrity requirements.

#### Safety Interlock System (SIS) {#sis}

The safety-rated control system with independent authority over safety permits, interlocks, inhibits, trips, and
protective actions within its allocated scope.
The SIS may use facility-supplied backup power and approved shared network infrastructure. The SIS retains authority
for protective actions when those services are degraded or unavailable.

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

#### Station {#station}

The observing facility at one of the ngGONG sites, including its building, instrumentation, and support equipment.

#### Station Agent {#station-agent}

The logical role within the [SCS](#scs) responsible for station-level orchestration.
It maps accepted station-level requests to controlled workflows or state transitions, coordinates participating components,
reconciles observed station behavior with requested outcomes, and determines station-level command results.
This term describes a logical responsibility and does not require a single process or deployment unit.

#### Station Autonomy {#station-autonomy}

The ability of the [SCS](#scs) to manage routine station operations without continuous direction from the
[OCS](#ocs). Autonomous operation is the norm, regardless of communications availability. The OCS may
redirect station activities as needed, but such intervention is exceptional. Local conditions,
[operational policy](#operational-policy), available resources, and [SIS](#sis) permits determine whether
observations continue, are limited, or stop.

#### Station Control System (SCS) {#scs}

The software system responsible for coordinated and autonomous operation of an individual ngGONG observing station.
It carries out station-level coordination within its allocated authority and interface boundaries as part of the
observatory software.

#### Station Zero {#station-zero}

The Boulder engineering test station used for physical integration and observing trials. It is a deployment target for the
[IVS](#ivs) and is separate from the dedicated IVS testbeds. It is not part of the six-station operational network that
delivers science data to the community.

#### Status {#status}

A description of an entity’s current condition based on one or more reported or derived values.

The Canonical SCS Operational Status consists of [Operational State](#operational-state), [Activity](#activity),
and [Health](#health).

### T {#letter-t}

#### Target / Setpoint {#target}

A **target** is the desired value or position a system is directed to attain or maintain.
A **requested target** is the value submitted to the receiving system.
An **accepted target** is the value that system has agreed to use.
A **setpoint** is the reference value a controller uses to regulate a controlled quantity.

### W {#letter-w}

#### WAN Failover {#wan-failover}

The automatic transfer of monitoring, authorized operational control, and engineering access from the primary fiber
wide area network (WAN) connection to the secondary wireless connection when the primary link fails. Bulk science
transfers wait for the primary link to return.
