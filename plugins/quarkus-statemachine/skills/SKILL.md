---
name: quarkus-statemachine
description: >
  Expert guidance for implementing workflow/state-machine patterns in Quarkus 3.36.0.
  Use when modeling state transitions with stateful CDI beans (enum-based states + transition rules),
  persisting workflow state safely (transaction boundaries, optimistic locking, outbox-style events),
  implementing durable long-running workflows with Temporal via the Quarkiverse `quarkus-temporal` extension,
  or wiring event-driven transitions using Quarkus Event Bus (`@ConsumeEvent`) or SmallRye Reactive Messaging.
  This skill explicitly calls out that Quarkus has no first-party equivalent to Spring Statemachine and guides
  you to pragmatic Quarkus-native alternatives.
---

# Quarkus Statemachine / Workflow Expert

## Overview

Quarkus does **not** ship a first-party "state machine framework" comparable to Spring Statemachine.
In Quarkus 3.36.0, you typically implement workflows using one of these approaches:

- **Stateful CDI bean**: a small, explicit in-process state machine (best for simple lifecycles)
- **Event-driven transitions**: use **Quarkus Event Bus** or **Reactive Messaging** to trigger transitions asynchronously
- **Durable orchestration**: use **Temporal** for long-running workflows, retries, timers, and resilience
- **External orchestrator**: integrate with **Conductor / Orkes Conductor** via REST/gRPC and treat Quarkus as workers

## When to Use

- "Model an Order lifecycle with explicit transitions and persistence"
- "Avoid race conditions when multiple events try to advance the same aggregate"
- "Trigger state transitions from Kafka/RabbitMQ/Event Bus messages"
- "Implement a long-running workflow with timers and retries (hours/days)"
- "Use Temporal with Quarkus and inject `WorkflowClient`"

## Instructions

### 1. Classify the Request

Choose the best fit:

- **Stateful CDI pattern**: enum-based states, in-process transitions, transactional persistence
- **Event-driven transitions**: Event Bus `@ConsumeEvent` and/or Reactive Messaging `@Incoming`
- **Temporal**: long-running orchestration with deterministic workflow code + activities
- **External orchestrator**: Conductor/Orkes where Quarkus handles activities/tasks

### 2. Load Relevant Reference Files

- **Lightweight in-process state machine** → `references/stateful-cdi.md`
- **Durable workflows with Temporal** → `references/temporal.md`
- **Event-driven transitions** → `references/event-driven-transitions.md`

### 3. Apply Quarkus Best Practices

- Prefer **explicit transitions** (a small finite set) over implicit booleans.
- Keep transition logic **transactional** with persistence to avoid partial updates.
- Avoid blocking work on the **event loop**; use `@ConsumeEvent(blocking = true)` or move work to a worker pool.
- For Temporal: keep workflow code **deterministic**; do side effects only in **activities**.

### 4. Validate Before Returning

- Ensure every transition is either **idempotent** or protected by **optimistic locking** / compare-and-swap.
- Ensure state changes and emitted events are consistent (outbox pattern when using messaging).
- For Temporal: ensure workflow code does not use `System.currentTimeMillis()`, `UUID.randomUUID()`, `Thread.sleep()`, or I/O.

## References

- **[stateful-cdi.md](./references/stateful-cdi.md)** — enum states, transition maps, persistence patterns, concurrency
- **[temporal.md](./references/temporal.md)** — Quarkiverse `quarkus-temporal`, `WorkflowClient`, workflows/activities, determinism
- **[event-driven-transitions.md](./references/event-driven-transitions.md)** — Event Bus (`@ConsumeEvent`), Reactive Messaging, non-blocking guidance

## Related Skills

- **quarkus-messaging** — Kafka/AMQP-driven workflows and retry/DLQ patterns
- **quarkus-rest** — exposing workflow endpoints (start/query/command) via REST
- **quarkus-security** — securing workflow commands and admin endpoints
