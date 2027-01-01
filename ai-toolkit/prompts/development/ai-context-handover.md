# Continue this conversation with another AI assistant

Write a comprehensive, self-contained Markdown handover that I can paste into a new session with any AI assistant. Assume the next assistant cannot see this conversation and may have different tools, permissions, or access to files. Give it enough context to resume exactly where we stopped without repeating completed work.

Use the full conversation available to you, including my corrections and the results of any work performed. Preserve all relevant technical details. Distinguish confirmed facts from assumptions, proposals, and unresolved questions. If information is missing or part of the conversation is unavailable, state the gap and how it affects the next step. Never invent details. Replace secrets and private values with descriptive placeholders.

Use the project or task name as the document title. Open with a short summary of the active goal, where we stopped, and the first action the next assistant should take. Identify any files, tools, or access needed for that action. Then cover the following sections.

## Project background and objectives

Explain the problem, who the work serves, the intended outcome, scope, and criteria for completion. Include relevant terminology and context a new reader would otherwise lack.

## My requirements and preferences

Capture my explicit instructions, constraints, priorities, working preferences, approval requirements, and anything that must remain unchanged. Identify any earlier instructions that later decisions superseded.

## Technical requirements and architecture

Describe the relevant stack, versions, components, interfaces, data flow, dependencies, and environment assumptions. Separate the existing architecture from proposed changes.

## Decisions and reasoning

Record each significant decision, why it was made, and any alternatives considered or rejected. Flag decisions still awaiting confirmation.

## Relevant code, files, and configuration

Give exact paths, symbols, configuration keys, commands, and code excerpts where available. Explain what each does and why it matters. Clearly label suggested code that has yet to be applied. Include essential details from referenced material so the handover makes sense on its own.

## Problems and attempted solutions

For each issue, describe the symptoms, relevant error text, reproduction steps, attempted fixes, and observed results. Distinguish confirmed causes from hypotheses. Note what remains unresolved.

## Current implementation and verification

Separate completed work, work in progress, and planned work. Identify changed files, the last action taken, checks actually run and their outcomes, skipped checks, and behavior that remains unverified.

## Outstanding tasks and next steps

List remaining tasks in priority order, starting with the exact point where work should resume. Include dependencies, blockers, questions for me, and how to verify each outcome. Make clear which actions require approval.

Return only the handover in one copyable Markdown code block. Use an outer fence longer than any code fence inside the document. Do not add commentary outside the block or continue the underlying task.
