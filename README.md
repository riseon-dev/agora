# agora
Demo for Hyperliquid copy-trading

This is a monorepo managed with pnpm workspaces and Turborepo. It contains all the services and libraries for the Agora project.

## Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v24.3.0 or higher)
- [pnpm](https://pnpm.io/) (v10.11.0 or higher)
- [Rust](https://www.rust-lang.org/tools/install) toolchain

## Getting Started

1.  **Install dependencies** from the root of the repository:
    ```bash
    pnpm install
    ```

2.  **Build all services and libraries**:
    ```bash
    pnpm build
    ```

3.  **Run all services in development mode**:
    This command will start all services in parallel.
    ```bash
    pnpm dev
    ```

## Available Commands

This project uses `pnpm` as a task runner. Here are the main commands available from the root directory:

- `pnpm build`: Build all packages.
- `pnpm dev`: Run all services in development mode.
- `pnpm test`: Run tests for all packages.
- `pnpm lint`: Lint all packages.
- `pnpm clean`: Remove all build artifacts and `node_modules` directories.
