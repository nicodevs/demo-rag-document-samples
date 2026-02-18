---
title: "CAD Standards"
category: "engineering"
tags: ["engineering", "technical"]
date: "2025-01-08"
author: "Engineering Team"
department: "Engineering"
version: "1.0"
access_level: "private"
---

# CAD Standards

## Overview

Zonda's CAD standards establish uniform practices for computer-aided design across all engineering disciplines. These standards ensure design consistency, facilitate collaboration, maintain data integrity, and support seamless integration with manufacturing systems. Compliance with these standards is mandatory for all engineering personnel and contractors working on Zonda projects.

## Software Platforms

Zonda utilizes CATIA V6 as the primary CAD platform for aerospace vehicle design, with Siemens NX as the secondary platform for specific manufacturing applications. SolidWorks is approved for tooling design and rapid prototyping projects. All engineers must maintain current certifications in their assigned CAD platform and participate in annual training updates.

File compatibility requirements mandate that all final deliverables be available in neutral formats (STEP AP242, IGES 5.3) in addition to native formats. Cross-platform data exchange follows ISO 10303 standards to ensure geometric and metadata fidelity.

## File Naming Conventions

All CAD files follow standardized naming conventions: [PROJECT]-[ASSEMBLY]-[PART]-[VERSION]-[DATE]. Project codes are assigned by program management (e.g., ZND-AV01 for the first aerospace vehicle program). Assembly codes use three-digit identifiers (001-999), part codes use four-digit identifiers (0001-9999), versions use alphanumeric progression (A, B, C), and dates use YYYYMMDD format.

Example: ZND-AV01-005-0234-C-20250108.CATPart indicates project ZND-AV01, assembly 005, part 0234, revision C, dated January 8, 2025. File names must not contain special characters, spaces, or non-ASCII characters.

## Model Structure and Organization

Part models must be fully constrained with dimensions traceable to design specifications. Reference geometry (datums, coordinate systems, construction planes) shall be organized in dedicated geometric sets named "Reference_Geometry". All models require a master coordinate system aligned with aircraft body axes (X-aft, Y-starboard, Z-down following aerospace conventions).

Assembly models utilize structured product trees with logical grouping of components. Major assemblies include fuselage, wing, empennage, propulsion, landing gear, and systems. Sub-assemblies nest within major assemblies following no more than five hierarchy levels. Assembly constraints prioritize axis-to-axis and surface-to-surface relationships over edge-based constraints.

## Layer and Annotation Standards

Drawing layers follow AIA NAS100 standards with standardized layer naming and properties. Layer 1 (continuous, white) contains visible part geometry. Layer 2 (dashed, yellow) shows hidden features. Layer 3 (center, green) displays centerlines and axes. Layer 4 (phantom, red) indicates alternate positions and adjacent parts. Layer 5 (continuous, cyan) contains dimensions and annotations.

Dimensions follow ASME Y14.5-2018 geometric dimensioning and tolerancing standards. All critical dimensions require tolerance specifications. Form, orientation, and position tolerances are applied using proper datum reference frames. Surface finish callouts follow ISO 1302 standards with appropriate roughness values for aerospace applications.

## Materials and Properties

All part models include assigned material properties from the approved materials library. Custom materials require approval from materials engineering before use. Material properties include density, elastic modulus, Poisson's ratio, thermal expansion coefficient, and yield strength. Mass properties must be validated and documented in design reviews.

## Version Control and Data Management

All CAD files are managed through the Dassault Enovia PLM system. Engineers check out files for editing, make required changes, and check in updated versions with descriptive comments. Major revisions increment the letter revision (A to B), while minor changes use decimal notation (B.1, B.2). Revision history is maintained within file properties and PLM records.

Baseline configurations are established at major milestones (PDR, CDR, first article) and locked against modification. Subsequent changes follow the formal change order process. Archive copies of superseded models are retained for seven years following project completion.

## Quality and Validation

All CAD models undergo validation checks before release. Automated checks verify model completeness, constraint status, naming convention compliance, material assignment, and mass property accuracy. Peer review is required for complex assemblies and flight-critical components. Design engineers sign digital release forms certifying model accuracy and compliance with standards.

## Performance Optimization

Models are optimized for performance by suppressing unnecessary features in assemblies, using simplified representations for large assemblies, employing lightweight components for non-critical views, and minimizing file sizes through geometry simplification where appropriate. Large assemblies utilize multi-user design techniques with component ownership assignment.
