---
title: "From Rule-Based Logic to LLM-Powered Agents"
date: 2026-12-06
categories:
  - AI Engineering
tags:
  - AI Agents
  - LLM
  - Python
  - Tool Calling
  - Software Engineering
excerpt: "From hardcoded tool selection to LLM-powered tool calling, exploring the engineering principles behind building AI agents."
---

# From Rule-Based Logic to LLM-Powered Agents

## The Starting Point: A Rule-Based Agent

My first implementation was a simple rule-based agent.

The application received user input, applied predefined rules, selected a tool, and executed it.

For example, a request to multiply two numbers would trigger the calculator tool.

Think of this as the "Hello World" of AI agents. Simple, but a valuable starting point for understanding the fundamental building blocks of agent development:

- Tools and their responsibilities
- Tool registration
- Argument handling
- Tool execution

But what was the limitation?

**Tool selection depended entirely on predefined application logic.**

The application could only select tools based on rules that I explicitly programmed. Supporting new ways of expressing user intent or introducing additional tools meant modifying that logic.

I wanted to move beyond this limitation.

## Introducing the LLM

I introduced an LLM into the decision-making process.

Instead of relying on hardcoded rules, I provided the LLM with available tool definitions and allowed it to determine which tool best matched the user's request.

The LLM became responsible for:

1. Understanding the user's intent.
2. Selecting an appropriate tool.
3. Generating structured arguments for that tool.

Consider this prompt:

`I want to multiply 34 and 50`

The LLM identifies the calculator tool and generates structured arguments:

```json
{
  "a": 34,
  "b": 50
}
```

My application receives the tool call, identifies the corresponding registered tool through the tool registry, validates the arguments, and executes it.

The important change is that tool selection is no longer hardcoded into the application. The LLM makes that decision dynamically based on the available tool definitions.

## System Architecture

![Architecture of my LLM-powered agent](assets/images/llm-agent-architecture.png)

The architecture separates decision-making from execution.

The LLM determines which tool to invoke and generates the arguments. The application remains responsible for resolving the tool, validating its arguments, and executing it.

This separation is an important foundation for building maintainable AI agents.

## The Engineering Behind It

Although the implementation is relatively simple, I wanted to maintain clear separation of responsibilities.

Remember the S in SOLID: **Single Responsibility Principle (SRP).**

A few design decisions were particularly important.

### 1. Generic Tool Abstraction

I introduced a generic `Tool` class to provide a common interface for different tools.

Each tool maintains its parameters, required arguments, and argument-handling responsibilities.

This provides a consistent way to define and work with different tools.

### 2.  Registry Pattern for Tool Registration

I used the Registry Pattern to manage available tools centrally.

The tool_registry provides a centralized mechanism to register and discover tool implementations.

When the LLM selects a tool, the application uses the registry to resolve the corresponding implementation.

This separates tool registration and discovery from the individual tool implementations.

It also makes the architecture easier to extend: introducing a new tool does not require changing the central tool-selection logic.

### 3. JSON Schema-Based Tool Definitions

Each tool exposes its definition through `get_Definition()`.

These definitions describe the tool's name, description, parameters, and expected argument structure using JSON Schema.

The LLM uses these definitions to understand which tools are available and how to invoke them.

### Applying SOLID and YAGNI

I deliberately avoided introducing additional abstraction layers before they were needed.

For example, I considered separating schema definitions into another module. However, the current implementation already maintains the necessary JSON schema through each tool's `get_Definition()` method.

Why introduce another abstraction when the current design is sufficient?

I want to follow the YAGNI principle: **You Aren't Gonna Need It.**

The objective is to build a working system with good engineering practices without overengineering the architecture.

## What's Next?

This is only the beginning.

The next challenge is to make the agent more capable of handling complex interactions.

I want to explore:

- Multiple tool calls and more complex workflows.
- Better argument validation and error handling.
- Tool execution results and follow-up reasoning.
- More robust agent architecture and design patterns.

I'm documenting this journey from fundamentals to more advanced, industry-oriented agent engineering.

**The goal is not just to learn AI. It's to learn how to engineer reliable AI systems.**

Stay tuned for the next implementation.