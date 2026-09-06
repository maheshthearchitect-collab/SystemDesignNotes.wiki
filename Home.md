Welcome to the SystemDesignNotes wiki!
# System Design Notes

This repository contains my personal system design learning notes.

The goal is not to memorize a final architecture.

Each problem is learned as an evolving journey:

1. Start with a simple design
2. Identify a real-world problem
3. Ask what breaks at scale
4. Explore possible solutions
5. Choose an appropriate solution
6. Evolve the architecture
7. Repeat

---

# How I Study

For each system design problem, I follow this pattern:

## Step 1 — Understand the problem

Before designing anything:

- What should the system do?
- Who are the users?
- What are the important APIs?
- What data do we need?
- What scale should we support?

---

## Step 2 — Start Simple

Start with the smallest working architecture.

```text
Client
  ↓
Application
  ↓
Database