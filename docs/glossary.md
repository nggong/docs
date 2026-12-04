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

### D {#letter-d}

#### Data Management System (DMS) {#dms}

The software system responsible for managing ngGONG science data, including ingest, processing, metadata management,
storage, preservation, and access.
Its boundaries with data acquisition, observatory operations, and external data consumers are defined by the applicable
requirements and interfaces.

#### Design Requirements Document (DRD) {#drd}

A document specifying requirements allocated to a system or subsystem, including software and controls.
It defines what that system or subsystem is required to accomplish and the constraints it must satisfy.

### I {#letter-i}

#### Interface Control Document (ICD) {#icd}

A document defining the contract between interacting systems or components.
It specifies the responsibilities and technical details needed for the participating systems or components to work together.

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

The high-level work currently being performed by a system, subsystem, or component.
Operational activity is distinct from operational state and from detailed execution status.

#### Operational Architecture Document (OAD) {#oad}

A document describing system responsibilities, functional allocations, boundaries, and interfaces within the observatory.
It provides the architectural context for requirements and design decisions across the participating systems.

#### Operational Concepts Document (OCD) {#ocd}

A document describing how the observatory is intended to operate, including operational scenarios and nominal and
off-nominal behavior.
It provides operational context for requirements, architecture, and detailed policies and workflows.

#### Operational Health {#operational-health}

The ability of a system, subsystem, or component to perform its allocated functions under current conditions.
Operational health is distinct from operational state and activity.

#### Operational Policy {#operational-policy}

A controlled rule or set of rules governing operational decisions and responses within the allocated scope of a system,
subsystem, or component.
Operational policies define the conditions under which activities may start, continue, change, or stop.

### S {#letter-s}

#### Safety Interlock System (SIS) {#sis}

The independent safety-rated control system responsible for safety permits, interlocks, inhibits, trips, and protective
actions within its allocated scope.
Other systems may consume SIS information and respond operationally to it; the SIS retains independent authority for its
safety enforcement.

#### Science Requirements Document (SRD) {#srd}

A document specifying the science drivers, performance requirements, and science-data-product requirements for ngGONG.
It provides the science basis for requirements allocated to the observatory's systems.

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
