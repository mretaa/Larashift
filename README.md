# Larashift
Intelligent, contract-driven Laravel migration engine for Rust and Go.

# Larashift

<p align="center">
  <img src="assets/logo.png" alt="Larashift Logo" width="180">
</p>

<p align="center">
  <strong>Deterministic Migration Engine</strong>
  <br>
  Migrate Laravel applications to Rust and Go, progressively and safely.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Early%20Development-orange" alt="Project Status">
  <img src="https://img.shields.io/badge/Core-Go-00ADD8?logo=go" alt="Go">
  <img src="https://img.shields.io/badge/Source-Laravel%20PHP-FF2D20?logo=laravel" alt="Laravel PHP">
  <img src="https://img.shields.io/badge/Targets-Rust%20%7C%20Go-black" alt="Targets">
  <img src="https://img.shields.io/badge/AI-Multi--Provider-blueviolet" alt="Multi Provider AI">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## Overview

**Larashift** is an AI-assisted migration tool designed to progressively rewrite Laravel PHP applications into Rust or Go.

Unlike traditional code transpilers, Larashift does not translate source code line by line.

It follows a deterministic, contract-driven approach that combines static analysis, explicit behavioral contracts, bounded AI code synthesis, and automated verification.

The goal is simple:

**Modernize Laravel applications without blindly rewriting years of business logic or compromising reliability.**

## Core Philosophy

Larashift is built around five fundamental principles:

- **Deterministic Analysis:** Understand the source application before generating anything.
- **Explicit Contracts:** Define expected behavior, dependencies, business rules, and side effects.
- **Bounded AI:** Generate code strictly within validated contracts.
- **Behavioral Verification:** Compare the original and migrated implementations.
- **Human Control:** Keep developers in control of sensitive and critical operations.

## How It Works

Larashift follows a four-stage migration pipeline.

### 1. Deterministic Extraction

Analyze the Laravel application and extract:

- PHP Abstract Syntax Trees (AST).
- Laravel routes and controllers.
- Eloquent models and relationships.
- Middleware and authorization rules.
- Blade templates and components.
- Dependencies and implicit behaviors.
- Database operations and side effects.

### 2. Explicit Contract Generation

Build structured contracts describing:

- DTOs and data structures.
- Business rules and invariants.
- Dependencies.
- Authentication and authorization.
- Expected HTTP responses.
- Side effects.
- Unknown or unresolved behaviors.

No critical assumption should be silently invented.

### 3. Bounded AI Synthesis

Use interchangeable AI providers to generate idiomatic target code.

The AI receives validated contracts, source context, and explicit generation constraints.

It does not independently redefine the application's business logic or security policies.

### 4. Verification Oracle

Validate generated code through:

- Compilation.
- Unit and integration tests.
- HTTP response comparison.
- JSON and HTML differential testing.
- Database state comparison.
- Side-effect verification.
- Regression detection.

Every migration should produce traceable verification evidence.

## Architecture

```text
                 LARAVEL PHP APPLICATION
                           |
                           v
                  DETERMINISTIC ANALYSIS
                           |
                           v
                 INTERMEDIATE REPRESENTATION
                           |
                           v
                    CONTRACT ENGINE
                           |
                           v
                    RISK & POLICY
                           |
                           v
                    AI SYNTHESIS
                           |
                  +--------+--------+
                  |                 |
                  v                 v
             RUST TARGET         GO TARGET
                  |                 |
                  +--------+--------+
                           |
                           v
                   VERIFICATION ORACLE
                           |
                           v
                  HUMAN APPROVAL
                           |
                           v
                 MIGRATION INTEGRATION
```

## Technology Stack

| Component | Technology |
|---|---|
| Core Engine | Go |
| CLI | Cobra |
| PHP Analysis | nikic/PHP-Parser |
| Intermediate Representation | Versioned JSON-based IR |
| Contracts | JSON Schema |
| Local Storage | SQLite |
| AI Integration | Multi-provider architecture |
| First Target | Rust |
| Rust HTTP Framework | Axum |
| Async Runtime | Tokio |
| Database Access | SQLx |
| Serialization | Serde |
| Future Target | Go |

## Migration Modes

Larashift is designed to support two migration strategies.

**1. Hybrid Migration**

Progressively migrate individual routes and components while the original Laravel application continues to operate.

**2. Full Project Export**

Generate an independent Rust or Go project while preserving the original Laravel source code.

## CLI Vision

The planned command-line interface:

```bash
# Initialize Larashift
larashift init

# Inspect the Laravel project
larashift inspect

# Analyze the application
larashift analyze --deep

# Generate the dependency graph
larashift graph

# Plan a Rust migration
larashift plan --target rust

# Generate migration contracts
larashift contract generate --all

# Review contracts
larashift contract review patients.show

# Generate Rust code
larashift generate patients.show --target rust

# Verify generated code
larashift verify patients.show

# Check migration status
larashift status

# Generate a migration report
larashift report
```

*These commands describe the planned interface and are not yet guaranteed to be implemented.*

## Security First

Larashift treats security as a fundamental architectural requirement.

- Source code is read-only by default.
- No automatic modification without explicit approval.
- Secrets must never be exposed to AI providers.
- Sensitive operations require human review.
- Generated code must pass validation before integration.
- Compiler and test execution must use isolated environments.
- Authentication, financial transactions, and critical business logic receive stricter migration policies.
- Every migration must be traceable and reversible.

**Larashift must be able to reject an unsafe or incomplete migration.**

## Project Status

<sub>Early development — Architecture and specifications phase.</sub>

Larashift is currently being designed.

The initial development roadmap:

- [ ] CLI foundation and project discovery.
- [ ] Laravel static analysis.
- [ ] PHP AST extraction.
- [ ] Dependency graph.
- [ ] Intermediate Representation (IR).
- [ ] Contract Engine.
- [ ] Risk and Policy Engine.
- [ ] Multi-provider AI integration.
- [ ] Rust code generation.
- [ ] Verification Oracle.
- [ ] Hybrid migration mode.
- [ ] Full project export.
- [ ] Blade migration.
- [ ] Go target backend.

## Vision

We believe application modernization should not require blindly rewriting years of software engineering.

Larashift aims to make progressive language migration safer, more transparent, verifiable, and maintainable.

**Understand first. Specify second. Generate third. Verify everything.**

---

## License

This project is intended to be released under the MIT License.

The final license and repository terms will be established with the initial public release.

---

<p align="center">
  <strong>Larashift</strong>
  <br>
  <sub>From Laravel to the next generation.</sub>
</p>
