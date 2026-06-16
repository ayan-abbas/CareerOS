# Contributing to Career OS

Thanks for your interest! Career OS is a personal career operating system — currently developed solo, but designed to be open-sourced later.

## Project Status

This project is in **pre-build / planning phase**. The `build_plans/` directory contains the full design.

## How to Contribute (later)

When the project is open for contributions, here's how it will work:

1. **Read the design docs** in `build_plans/` before writing code
2. **Open an issue** describing what you want to change/add
3. **Fork and branch** from `main`
4. **Follow the existing code style** (Python: ruff, TypeScript: eslint + prettier)
5. **Write tests** for new backend endpoints and agent logic
6. **Submit a PR** with a clear description of what changed and why

## Architecture

See `build_plans/architecture.md` for the full system design. Key principle: **all data flows through the FastAPI backend**. No frontend-to-database direct access. No agent-to-database direct access.

## Code of Conduct

Be respectful. Be constructive. Focus on the work.
