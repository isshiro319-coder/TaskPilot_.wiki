# Agent Design

## Agent Overview

TaskPilot uses a single AI agent designed to prioritize user-provided tasks.

The agent combines LLM-based reasoning with Python-based validation and processing.

## Agent Role

The agent acts as a **task prioritization assistant**.

Its responsibility is to analyze tasks, compare their urgency and importance, verify its decisions, and produce a useful prioritized result.

## Agent Goal

The main goal is:

> Determine which tasks should be completed first and explain why.

## Inputs

The agent receives:

* Task descriptions
* Deadlines
* Importance
* Relevant task context

## Processing Flow

### 1. Analyze

The agent interprets the provided tasks and identifies relevant factors such as deadlines, importance, and context.

### 2. Prioritize

The agent compares the tasks and assigns appropriate priority levels.

### 3. Verify

The result is checked to identify potentially unreasonable or inconsistent priorities.

### 4. Correct

If the verification identifies a problem, the agent re-evaluates the affected priorities.

### 5. Output

The final result contains:

* Prioritized tasks
* Priority levels
* Reasoning
* Recommended next actions

## State

TaskPilot maintains the following logical state during execution:

`Tasks → Parsed Tasks → Priority Analysis → Initial Priorities → Validation Result → Final Priorities`

## Failure Handling

The system accounts for:

* Empty input
* Invalid task formats
* Missing information
* LLM/API failures
* Invalid LLM responses
* Poor prioritization results
* Repeated execution

## AI vs Python Responsibilities

**AI / LLM:**

* Understand task descriptions
* Reason about urgency and importance
* Compare competing tasks
* Generate explanations
* Re-evaluate priorities

**Python:**

* Accept and validate input
* Control the execution flow
* Handle errors
* Process results
* Format the final output