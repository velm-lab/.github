<p align="center">
  <img src="https://raw.githubusercontent.com/velm-lab/.github/main/profile/assets/velm-banner.png" alt="Velm butterfly emblem. Familiar language. New territory. Kotlin to Yul to EVM." width="1500">
</p>

# Velm

**Kotlin contracts. Ethereum bytecode.**

Velm is an experimental Kotlin-to-EVM compiler for Ethereum smart contracts. It compiles a restricted Kotlin contract language through typed IR and Yul to Shanghai EVM bytecode.

## Write contracts in Kotlin

A small example from the current restricted contract language:

```kotlin
import dev.velm.api.*

@View
fun get(): U256 = load(0)

@External
fun increment(by: U256): U256 {
    val next = add(load(0), by)
    store(0, next)
    return next
}
```

## Compilation path

```mermaid
flowchart LR
    K["Kotlin contract"] --> I["Typed IR"]
    I --> Y["Yul"]
    Y --> E["Shanghai EVM"]
    classDef source fill:#29213d,stroke:#b59aff,color:#f4f1ff
    classDef middle fill:#1d2335,stroke:#a8b9f2,color:#f4f1ff
    classDef target fill:#232039,stroke:#c3b5f5,color:#f4f1ff
    class K source
    class I,Y middle
    class E target
```

Velm checks the supported contract language before emitting Yul; pinned solc-js produces EVM bytecode. This is a compiler preview, not general Kotlin on Ethereum.

## Explore

- [Velm Handbook](https://github.com/velm-lab/handbook) — development workflow, engineering controls and release policy.
- **Compiler source — publication pending owner review.** The compiler repository, quickstart and executable examples will be linked here after publication.

## Available in the local preview

| Capability | Current boundary |
| --- | --- |
| State and arithmetic | Scalar storage, checked `U256` arithmetic and explicit rejection on invalid operations |
| Address-based ledgers | `Address → U256` and `Address → Address → U256` mappings |
| Events | Scalar arguments and indexed fields |
| Core ERC20 example | Fixed supply; `totalSupply`, `balanceOf`, `transfer`, `approve`, `allowance`, `transferFrom`; `Transfer` and `Approval` events |
| Developer tools | CLI and JVM compilation, project initialization and editable local contract tests |

**Experimental, restricted Kotlin.** General Kotlin, optional token string metadata, external contract calls, permit and mint/burn extensions are unsupported. Public-chain deployment is not provided. The core ERC20 example is not an audit, an OpenZeppelin replacement or a production-readiness claim.

Local developer-preview checks have passed on macOS arm64 with JDK17/21, including installed-user journeys and independent native execution. The frozen candidate still needs owner approval for source publication and a new hosted Linux CI run. There is no Maven Central/Gradle Plugin Portal package or downloadable release yet.

## Roadmap

| Status | Work | Evidence or next decision |
| --- | --- | --- |
| Completed locally | Restricted compiler, core ERC20 example and first-user verification | Local checks completed; scope and platform limits apply |
| Published | Organization introduction and independent handbook | Documentation repositories are publicly accessible |
| In progress | Developer-preview publication preparation | Source candidate frozen; owner review pending. New hosted Linux CI follows approved upload |
| Under consideration | Further contract-language coverage and broader platform qualification | Scope, acceptance checks and priority require review; no committed dates |

Documentation publication does not publish the compiler or authorize package releases. Future features are proposals until their scope is reviewed.

## Maintenance and rights

Maintained by [velm-labs](https://github.com/velm-labs). External contributions are currently closed. Original materials are proprietary and require prior written permission except applicable law/hosting terms; third-party rights remain separate. Read the handbook’s [rights policy](https://github.com/velm-lab/handbook/blob/main/guides/rights-and-security.md). Each repository carries its own license and contribution policy.
