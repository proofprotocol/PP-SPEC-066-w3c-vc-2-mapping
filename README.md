# PP-SPEC-066: Proof of Efficacy Mapping to W3C Verifiable Credentials Data Model v2.0

<!-- DRAFT-BANNER -->
> **DRAFT, under revision (December 7, 2026).** This specification is being corrected. Do not implement against this version until this notice is removed.

**Status:** DRAFT v0.2
**Author:** Craig Thomas Ellrod
**License:** CC BY 4.0. See LICENSE.md.

**Normative specification:** [`PP-SPEC-066-W3C-Verifiable-Credentials-Data-Model-2.0-Mapping.md`](./PP-SPEC-066-W3C-Verifiable-Credentials-Data-Model-2.0-Mapping.md)

## Purpose

This repository defines a Proof Protocol mapping between Verifiable Credentials Data Model v2.0, W3C Recommendation, 15 May 2025 and Proof Protocol evidence, efficacy, and proof semantics.

W3C Verifiable Credentials Data Model v2.0 is treated as an interoperability standard that can express, carry, or register Proof Protocol artifacts. Proof Protocol remains framework-agnostic and independently establishes whether a selected control performed as claimed.

## Repository contents

- `PP-SPEC-066-W3C-Verifiable-Credentials-Data-Model-2.0-Mapping.md`: normative mapping specification
- `README.md`: repository overview
- `LICENSE`: license for original Proof Protocol material
- `CONTRIBUTING.md`: contribution guidance
- `CITATION.cff`: citation metadata

## Architectural principle

> **Threat, control, audit, regulatory, and interoperability frameworks are pluggable inputs to Proof Protocol. Proof Protocol is framework-agnostic.**

External frameworks and standards identify what may be tested or how results may be carried. Proof Protocol independently establishes whether a control worked and what evidence proves the result.

## Ownership and external-framework notice

The Proof Protocol mapping is independently authored. W3C Verifiable Credentials Data Model v2.0 names, identifiers, trademarks, and upstream materials remain subject to their respective ownership and licensing. Mapping establishes interoperability, not dependency, endorsement, certification, or transfer of ownership. No affiliation, endorsement, certification, or sponsorship by the World Wide Web Consortium (W3C) or the W3C Verifiable Credentials Working Group is implied.

This specification references Verifiable Credentials Data Model v2.0, W3C Recommendation, 15 May 2025, https://www.w3.org/TR/2025/REC-vc-data-model-2.0-20250515/. Copyright © 2025 World Wide Web Consortium. W3C® liability, trademark and permissive document license rules apply. No W3C text is reproduced.

Proof Protocol, ProofStamp, ProofBundle, and ProofRegister are trademarks of Craig Thomas Ellrod.
