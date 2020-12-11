# tpm-fighter-logic

Handles cryptographic operations, hardware policy enforcement, and core combat logic for a system utilizing TPM security modules.

## Overview

`tpm-fighter-logic` is a low-level framework designed to manage the complex interaction between hardware security modules (TPM), policy enforcement, cryptographic operations, and the core algorithmic logic required for combat or system state management. It provides the foundation for secure and policy-driven execution within a constrained environment.

## Features

*   **TPM Security Integration:** Implements routines for interacting with TPM hardware, including parameter encryption and unsealing operations.
*   **Hardware Policy Enforcement:** Manages and enforces defined policies related to system operation via dedicated policy modules.
*   **Cryptographic Operations:** Provides functions for performing secure cryptographic calculations, leveraging the capabilities of the TPM.
*   **Core Combat Logic:** Contains the essential logic required for the system's operational combat or state transitions.
*   **System State Management:** Includes modules for managing power states, clock settings, and data buffering for reliable operation.
*   **Communication Layer:** Features a socket-based server implementation for external communication.

## Setup

This project requires a compilation environment capable of handling low-level C programming, typically involving access to specific hardware interfaces or TPM libraries.

### Prerequisites

*   A C compiler (e.g., GCC).
*   Access to the target hardware and TPM security modules.
*   Relevant TPM libraries and headers (details depend on the specific implementation environment).

### Building the Project

To compile the codebase, navigate to the root directory and use your preferred build system (e.g., Makefile):

```bash
# Example compilation command (assuming source files are in the current directory)
gcc -o tpm_fighter_logic \
    sdl_power.h wolfcose.c gap_buffer.c clock_set.c \
    boxlite_demo.c unseal.c policy_nv.c fighter_common.c \
    fwtpm_nv.h code_dump.c locale_formatter.c \
    video_capture.c tpm2_param_enc.c socket_server.c
```

## Usage

The core functionality is accessed through the integrated modules:

1.  **TPM Operations:** Utilize functions in `tpm2_param_enc.c` and `unseal.c` to manage TPM-specific keys and secrets.
2.  **Policy Management:** Use the `policy_nv.c` module to enforce hardware-backed security policies.
3.  **System Control:** Manage system state via functions in `sdl_power.h` and `clock_set.c`.
4.  **Communication:** The `socket_server.c` module allows the system to communicate state and results externally.
5.  **Core Logic:** The `fighter_common.c` module defines the fundamental combat and state transition algorithms.