# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate a custom agent team for building Mona's Project Pulse dashboard.

## Orchestrator

- **Model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the specialist agents, turns the plan into phases, manages file ownership and dependencies, runs independent work in parallel where possible, and verifies the integrated result.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository, documentation, dependencies, and edge cases, then produces an ordered implementation plan with assignments, dependencies, parallel work, risks, and validation expectations. The Planner does not write code.
- **Definition:** `.github/agents/planner.agent.md`

## Coder

- **Model:** GPT-5.5 (copilot)
- **Responsibility:** Implements assigned application logic and support configuration with clear, testable code, explicit errors, and repository-consistent structure. For Project Pulse, the Coder can also prepare the assigned launch configuration and make the dashboard easy to run.
- **Definition:** `.github/agents/coder.agent.md`

## Designer

- **Model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Leads UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and visual design. For Project Pulse, the Designer creates a polished dashboard with project cards, status and priority treatments, readable spacing, and responsive styling.
- **Definition:** `.github/agents/designer.agent.md`

The Orchestrator will first obtain a plan, then coordinate the Designer and Coder through explicit phases and file scopes, using the Planner's dependency and validation guidance.
