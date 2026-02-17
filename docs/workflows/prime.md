# Prime: Context Loading Workflow

## Objective

Build comprehensive understanding of the codebase by analyzing structure, documentation, and key files using OpenCode tools.

## Process

### 1. Analyze Project Structure

List all tracked files:
- Use Bash: `git ls-files`

Explore directory structure:
- Use Glob: `**/*` with appropriate filtering
- Use Bash: `ls -R` for quick overview if needed

### 2. Read Core Documentation

- Read `AGENTS.md` for project rules and workflow index
- Read `README.md` at root and in major directories
- Read architecture documentation in `docs/`

### 3. Identify and Analyze Key Files

Based on structure, identify and analyze:
- Configuration: `package.json`, `pyproject.toml`, `tsconfig.json`, etc.
- Entry points: `src/index.ts`, `main.py`, `app.js`
- Core definitions: Use `lsp_symbols` to map out important classes and functions
- Implementation details: Use `lsp_goto_definition` to trace dependencies

### 4. Understand Current State

Check recent activity:
- Use Bash: `git log -n 10 --oneline`

Check status:
- Use Bash: `git status`

## Output Report

Provide a concise summary covering:

### Project Overview
- Purpose and type of application
- Primary technologies and frameworks
- Current version or development state

### Architecture
- Overall structure and organization
- Key architectural patterns identified
- Important directories and their roles

### Tech Stack
- Languages and versions
- Frameworks and major libraries
- Build tools and package managers
- Testing frameworks

### Core Principles
- Code style and conventions observed in `AGENTS.md`
- Documentation standards
- Testing approach

### Current State
- Active branch
- Recent changes or current development focus
- Immediate observations or technical debt noted
