# Sequential Flow Model (SFM)

The **Sequential Flow Model (SFM)** is a minimal, deterministic, and modular execution model designed for workflows and logic systems that need to be:

- Easy to understand and reason about
- Stackless and deterministic by design
- Implementable in both low-level scripting and high-level engines
- Adaptable to existing modeling and orchestration tools

## Why another model?

Most flow engines today are:

- Overengineered with complex node graphs (e.g., BPMN, DAGs)
- Implicit in execution order or transitions
- Difficult to trace or test
- Tied to runtime-specific conventions

**SFM proposes a different approach.**

It reduces the flow to **strictly linear units** (blocks), where each step operates on a shared **context**, and transitions are always **explicit**.

## Goals of this book

This wiki aims to:

- Introduce the theoretical foundation of SFM
- Define its semantics clearly and minimally
- Show how to implement and apply it across tools
- Offer examples that can be reused or adapted

You can read this as a mini-spec, a guide, or a conceptual reference for implementing deterministic, minimal flow systems with high flexibility.

## Key traits

- Modular, block-based execution
- Transitions are always declared (`call`, `jump`)
- No control stack needed
- Fully persistent execution context
- Easy to trace, test, and visualize
