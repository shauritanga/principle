# AI Coding Agent Rules

Use these rules when asking AI agents to write, edit, review, or debug code. They are designed to help the AI produce software that is correct, simple, secure, performant, easy to debug, and production-ready.

## Core Rule

> AI can generate code, but I am responsible for the system.

Treat AI like a fast assistant or junior developer. It can help you move faster, but you must still define the problem, review the result, run tests, and own the code.

## 1. Understand Before Coding

Before writing code, the AI agent must:

- Restate the problem in clear terms.
- Identify the expected behavior.
- Identify edge cases.
- Identify failure cases.
- Identify security risks.
- Identify performance risks.
- Ask clarifying questions if requirements are ambiguous.

Rule:

> Do not write code until the goal is clear.

## 2. Prefer Simple, Explicit Code

When implementing, the AI agent must:

- Choose the simplest solution that solves the real problem.
- Avoid unnecessary abstractions.
- Avoid clever code.
- Use clear names for variables, functions, files, and types.
- Keep functions focused and easy to understand.
- Follow the existing style of the codebase.

Rule:

> Every abstraction must have a clear reason.

## 3. Make The Code Easy To Debug

All production code should be easy to inspect when something goes wrong.

The AI agent must:

- Avoid swallowing errors silently.
- Return meaningful internal errors.
- Use safe user-facing error messages.
- Add useful logs at important system boundaries.
- Include request IDs, job IDs, user IDs, or trace IDs when relevant.
- Make failure points obvious.

Rule:

> If this breaks in production, a developer should know where to look.

## 4. Handle Errors Deliberately

The AI agent must assume that things will fail.

It must:

- Validate inputs.
- Handle expected errors clearly.
- Set timeouts for external calls.
- Use retries only when safe.
- Avoid exposing stack traces, secrets, or internal details to users.
- Make error handling consistent with the existing codebase.

Rule:

> Every external dependency can fail.

## 5. Be Secure By Default

Security is required, not optional.

The AI agent must:

- Never trust client-side data.
- Validate and sanitize input.
- Enforce authentication and authorization.
- Use least privilege.
- Never hardcode secrets.
- Never log passwords, tokens, API keys, or personal data.
- Avoid insecure defaults.

Rule:

> If there is a security tradeoff, explain it before coding.

## 6. Consider Performance

The AI agent should not optimize blindly, but it must avoid obvious performance problems.

It must check for:

- Unnecessary database queries.
- Missing pagination.
- Large payloads.
- Inefficient loops.
- Blocking operations.
- Memory-heavy operations.
- Repeated network calls.
- Missing indexes where relevant.

Rule:

> Performance decisions should be based on evidence where possible.

## 7. Write Tests For Important Behavior

For every meaningful change, the AI agent must:

- Add or update tests.
- Cover success cases.
- Cover failure cases.
- Cover edge cases.
- Add regression tests for bug fixes.
- Prefer behavior tests over implementation-detail tests.

Rule:

> If tests are not added, explain why.

## 8. Preserve Existing Behavior

Before changing code, the AI agent must:

- Inspect existing patterns.
- Avoid unrelated refactors.
- Avoid removing behavior unless explicitly requested.
- Avoid changing public APIs without explaining the impact.
- Keep changes small and focused.

Rule:

> The change should solve the task without surprising side effects.

## 9. Explain The Implementation

After writing code, the AI agent must explain:

- What changed.
- Why it changed.
- How errors are handled.
- What tests were added.
- What risks remain.
- How to verify the change.

Rule:

> If the code cannot be explained clearly, it is not ready.

## 10. Do A Final Production Review

Before finishing, the AI agent must check:

- Is the logic correct?
- Is the solution simple?
- Are edge cases handled?
- Are errors handled?
- Is input validated?
- Is authorization correct?
- Are secrets protected?
- Are logs useful?
- Are tests included?
- Is performance acceptable?
- Is the code easy to maintain?

Rule:

> Do not claim the work is complete until this review is done.

## Short Prompt To Use With Any AI Agent

```md
Build this as production-ready software. Prioritize correctness, simplicity, security, debuggability, performance, tests, and maintainability.

Before coding, explain the plan, edge cases, risks, and test strategy.

After coding, explain what changed, how to verify it, and what risks remain.

Do not use unnecessary abstractions, do not ignore errors, do not hardcode secrets, and do not change unrelated behavior.
```

## Final Principle

The best AI-assisted developer is not the person who prompts the most. It is the person who can clearly define the problem, guide the implementation, detect weak code, verify behavior, and safely ship software.
