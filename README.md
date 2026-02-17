# OpenCode Project Template

## 1. What is this?
This is a structured foundation for building high-quality software with AI agents. It provides a modular, rule-based architecture designed to maximize agentic performance through clear workflows and persistent context management.

## 2. Quick Start
1.  **Initialize**: Run the setup script to configure your project.
2.  **Define**: Update `AGENTS.md` with your specific project goals and tech stack.
3.  **Plan**: Create your first feature plan in `.sisyphus/plans/`.
4.  **Execute**: Start the work loop following the PIV process.

## 3. Template Structure
```text
.
├── AGENTS.md                # Project hub and entry point for agents
├── docs/
│   ├── workflows/           # Step-by-step PIV loop instructions
│   └── auto/                # Auto-generated project documentation
└── .sisyphus/
    ├── plans/               # Structured roadmaps and task lists
    ├── notepads/            # Session-specific learnings and decisions
    └── evidence/            # Verification logs and task artifacts
```

## 4. Workflow Overview (PIV Loop)
Our development cycle follows a rigorous loop to ensure quality at every stage:

```text
  [ Prime ] --> [ Plan ] --> [ Execute ] --> [ Validate ] --> [ Review ]
      ^                                                           |
      └-----------------------------------------------------------┘
```

*   **Prime**: Initialize context and load necessary skills.
*   **Plan**: Break down features into atomic, verifiable tasks.
*   **Execute**: Perform the actual code changes.
*   **Validate**: Verify changes with tests and diagnostics.
*   **Review**: Reflect on patterns and update the system.

## 5. How It Works
The `AGENTS.md` file serves as the central hub. Agents read this file first to understand the project landscape, tech stack, and available workflows. This pattern prevents context drift and ensures every agent starts with the same foundational knowledge.

## 6. Customizing the Template
To adapt this template for your specific needs, refer to `docs/workflows/setup-project.md`. It contains instructions for modifying the directory structure, updating the tech stack definitions, and tailoring the PIV loop for your team's needs.

## 7. Key Principles
The template is built on five meta-skills essential for AI-driven development:
1.  **PRD-first development**: Build nothing without a clear definition.
2.  **Modular rules architecture**: Keep instructions atomic and composable.
3.  **Command-ify everything**: Turn complex workflows into repeatable scripts.
4.  **Context reset**: Frequently clear out noise to maintain precision.
5.  **System evolution mindset**: Constantly improve the rules and workflows.
