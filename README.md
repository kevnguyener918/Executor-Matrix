# Executor-Matrix

A framework for managing stateful execution chains, advanced resource tracking, and detailed protocol logic, designed for complex, multi-stage operational flows.

Executor-Matrix provides the architecture necessary to manage complex distributed or sequential tasks by defining precise execution states, handling resource allocation efficiently, and enforcing layered protocol behavior. It serves as a robust foundation for systems requiring precise control over execution context and dependency mapping.

## Features

*   **Stateful Execution Management:** Defines and enforces complex execution paths (chains) where the context at each step must be tracked and validated.
*   **Protocol Logic Implementation:** Houses the detailed, granular logic governing system operations and inter-module communication, critical for maintaining system integrity.
*   **Resource Tracking:** Includes mechanisms for monitoring and managing resources utilized throughout the execution chain.
*   **Permission and Access Control:** Implements detailed permission management layers necessary for secure execution environments.
*   **Modular Processing:** Incorporates various specialized processing modules (e.g., data loaders, flow handlers, proxy management, notification systems) to facilitate complex operational tasks.
*   **Testing and Validation:** Extends functionality with comprehensive testing utilities to ensure the reliability of state transitions and protocol adherence.

## Getting Started

### Prerequisites

This project is built in Rust. Ensure you have the Rust toolchain installed on your system.

```bash
# Install Rust (using rustup)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Setup

Clone the repository and build the project dependencies.

```bash
git clone https://github.com/kevnguyener918/Executor-Matrix.git
cd Executor-Matrix
# Building dependencies
cargo build --release
```

The framework is accessed via the logic defined within the `src/` directory and configurable via `module_config.toml`.

## Project Structure

The repository is structured around several core modules and domain-specific processing units designed to handle state, execution, and coordination:

- **Core Logic (src/):** Contains the central operational units, including:
    - **Execution Handlers:** Logic defining how state transitions occur (`step_execution_handler.rs`).
    - **State Management:** Structures managing distributed state and context (`obscura_state.rs`, `session_manager.rs`).
    - **Protocol & Rules:** The core logic governing how chains interact and communicate (`consensus_protocol_logic.rs`).
    - **Loaders & Processors:** Modules responsible for injecting data, loading instructions, and transforming information (`protein_loader.rs`, `instruction_handler.rs`, `transformer_model_impl.rs`).
    - **Persistence & Logging:** Handlers for recording and auditing execution activities (`audit_log.rs`, `triggers_storage.rs`).
    - **Abstraction Layers:** Mechanisms for external interfaces such as proxy management (`proxy.rs`), input capture, and flow extraction.
- **Configuration:**
    - `module_config.toml`: Manages system configuration, settings, and operational parameters.
- **Test Suite:**
    - Dedicated test modules (`src/*.rs`, `deployment_controller_tests.rs`, `src/statefulset_tests.rs`, etc.) ensuring the robust operation and correctness of stateful logic, resource management, and protocol adherence across all execution paths.