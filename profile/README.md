# Velm

**Kotlin contracts. Ethereum bytecode.**

Velm is an experimental Kotlin-to-EVM compiler for Ethereum smart contracts. It compiles a restricted Kotlin contract language through typed IR and Yul to Shanghai EVM bytecode.

## Explore

- [Velm Handbook](https://github.com/velm-lab/handbook) — development workflow, engineering controls and release policy.
- **Compiler source — publication pending owner review.** The compiler repository, quickstart and executable examples will be linked here after publication.

## Current scope

Scalar state, address-keyed and two-address-key mappings, checked arithmetic, scalar events and a fixed-supply core ERC20 example. General Kotlin, optional string metadata, external calls and deployment are outside the current preview.

The local developer-preview checks have passed on macOS arm64 with JDK17/21, including installed-user and independent native execution checks. Source publication and a new hosted Linux CI run are pending. No Maven Central/Gradle Plugin Portal package or downloadable release is available yet.

## Maintenance and rights

Maintained by [velm-labs](https://github.com/velm-labs). External contributions are currently closed. Original materials are proprietary and require prior written permission except applicable law/hosting terms; third-party rights remain separate. Read the handbook’s [rights policy](https://github.com/velm-lab/handbook/blob/main/guides/rights-and-security.md). Each repository carries its own license and contribution policy.
