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

#### Activity {#activity}

The task or operation an entity is currently performing, such as acquiring an exposure, slewing to a target, or transferring a data product.

### C {#letter-c}

#### Condition {#condition}

An observed or inferred circumstance relevant to operation, such as a wind limit being exceeded, a timing reference being lost, or an interlock being active. A condition can trigger a state transition or affect a health assessment.

### D {#letter-d}

#### Data Management System (DMS) {#dms}

The software system responsible for managing ngGONG science data, including ingest, processing, metadata management,
storage, preservation, and access.
Its boundaries with data acquisition, observatory operations, and external data consumers are defined by the applicable
requirements and interfaces.

#### Design Requirements Document (DRD) {#drd}

A document specifying requirements allocated to a system or subsystem, including software and controls.
It defines what that system or subsystem is required to accomplish and the constraints it must satisfy.

### H {#letter-h}

#### Health {#health}

An assessment of an entity’s current ability to perform its allocated functions, including any degradation or loss of capability.

### I {#letter-i}

#### Identity {#identity}

The information that distinguishes a particular entity, instance, or version from others. Examples include a station identifier, an instrument serial number, a software build identifier, and a configuration revision.

#### Interface Control Document (ICD) {#icd}

A document defining the contract between interacting systems or components.
It specifies the responsibilities and technical details needed for the participating systems or components to work together.

### L {#letter-l}

#### Lifecycle Status {#lifecycle-status}

The current stage or outcome of a particular item or operation as it progresses through a defined sequence. For example, a command may be accepted, executing, completed, or failed.

### M {#letter-m}

#### Managed Subsystem {#managed-subsystem}

A subsystem coordinated or supervised by another system or component.
It remains authoritative for the actual state, execution status, health, faults, readiness, capabilities, and other
information allocated to its scope.

### O {#letter-o}

#### Observatory {#observatory}

The integrated ngGONG system that acquires, processes, preserves, and distributes solar observations. It includes the observing stations and their instruments, the central control and data systems, and the communications and supporting infrastructure needed to perform those functions.

#### Observatory Control System (OCS) {#ocs}

The software system responsible for coordinating and supervising operation of the ngGONG observing network.
It provides observatory-level operational intent and visibility of station status.
Station control systems retain responsibility for station-local coordination and execution within their allocated scope.

#### Operational Activity {#operational-activity}

The high-level [activity](#activity) reported for a system, subsystem, or component.

#### Operational Architecture Document (OAD) {#oad}

A document describing system responsibilities, functional allocations, boundaries, and interfaces within the observatory.
It provides the architectural context for requirements and design decisions across the participating systems.

#### Operational Concepts Document (OCD) {#ocd}

A document describing how the observatory is intended to operate, including operational scenarios and nominal and
off-nominal behavior.
It provides operational context for requirements, architecture, and detailed policies and workflows.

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

### S {#letter-s}

#### Safety Interlock System (SIS) {#sis}

The independent safety-rated control system responsible for safety permits, interlocks, inhibits, trips, and protective
actions within its allocated scope.
Other systems may consume SIS information and respond operationally to it; the SIS retains independent authority for its
safety enforcement.

#### Science Requirements Document (SRD) {#srd}

A document specifying the science drivers, performance requirements, and science-data-product requirements for ngGONG.
It provides the science basis for requirements allocated to the observatory's systems.

#### State {#state}

A discrete condition of an entity within a defined model. The model specifies the allowed states, what each state means, and the rules for moving between them.

#### Station {#station}

The observing facility at one of the ngGONG sites, including its building, instrumentation, and support equipment.

#### Station Agent {#station-agent}

The logical role within the [SCS](#scs) responsible for station-level orchestration.
It maps accepted station-level requests to controlled workflows or state transitions, coordinates participating components,
reconciles observed station behavior with requested outcomes, and determines station-level command results.
This term describes a logical responsibility and does not require a single process or deployment unit.

#### Station Control System (SCS) {#scs}

The software system responsible for coordinated and autonomous operation of an individual ngGONG observing station.
It carries out station-level coordination within its allocated authority and interface boundaries as part of the
observatory software.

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
