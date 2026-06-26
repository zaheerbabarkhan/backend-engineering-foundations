# Design

This document explains how **Backend Engineering Foundations** is designed to
teach.

The goal is not to throw a long list of backend topics at the reader and ask
them to keep up.

The goal is to help a beginner understand **why** backend ideas exist before
asking them to learn the names of tools, systems, or patterns.

## The Main Idea

Many learning resources start from the outside.

They begin with the finished thing:

```text
Protocol
Database
Queue
Cache
Cloud Service
```

This repository starts from the inside.

We begin with the reason something became necessary in the first place.

That usually means moving through ideas in this order:

```text
Problem
  ->
Constraint
  ->
First Principle
  ->
Engineering Solution
  ->
Trade-offs
  ->
Technology
```

The exact order may bend a little when needed, but the spirit stays the same:
**understand the reason before memorizing the name**.

## What "First Principles" Means Here

A **first principle** is a simple truth that helps explain why a system works
the way it does.

It is not a fancy term. It just means we keep asking:

- What problem appeared?
- Why was that problem difficult?
- What basic truth explains it?
- What kind of solution follows from that truth?

This helps the learner build understanding from the ground up.

Instead of saying, "here is a tool, now remember it," we say, "here is the
problem people ran into, and here is why a certain kind of solution made
sense."

## The Learning Model

Each major idea in this repository should be taught through a simple structure.

### 1. Problem

We start with a real problem.

The learner should first see what was going wrong, what was missing, or what
people were trying to make possible.

### 2. Constraint

Next, we explain what made the problem hard.

A problem becomes an engineering problem when there is some limit, trade-off,
or difficulty involved.

### 3. First Principle

Then we identify the basic truth underneath the situation.

This is the part that helps the learner stop memorizing and start reasoning.

### 4. Engineering Solution

After that, we show the general shape of the solution.

At this stage, the learner should understand the idea without depending on a
specific product name.

### 5. Trade-offs

Then we explain the cost of the solution.

Every useful solution solves one problem while introducing new complexity,
limits, or decisions.

### 6. Technology

Only after the learner understands the problem and the reasoning behind the
solution do we introduce concrete technologies or implementations.

That way, the technology feels like an answer to a question, not a random item
on a checklist.

## A Gentle Example: Why HTTP Exists

Instead of starting by saying, "learn HTTP," we can begin with a simpler
question:

> How can one machine ask another machine for information in a consistent way?

From there, we can walk through the model.

```text
Problem:
Computers need a way to request and send information to each other.

Constraint:
If every program communicates differently, systems become hard to build,
understand, and connect.

First Principle:
Communication becomes easier when both sides follow a shared structure.

Engineering Solution:
Define a standard way for a client to send a request and for a server to send
back a response.

Trade-offs:
Standardization makes systems easier to connect, but it also introduces rules,
formats, and limitations that engineers need to understand.

Technology:
HTTP is one widely used protocol that solves this kind of problem.
```

Now the learner meets HTTP as a response to a real need, not as an isolated
term to memorize.

That is the kind of teaching this repository aims for.

## Why This Matters

Tools change.

Names change.

Ecosystems change.

But the deeper problems behind backend engineering show up again and again.

If a learner understands those problems, the constraints around them, and the
principles behind the solutions, they will be able to learn new technologies
with much less fear and much more confidence.

This repository is designed to build that kind of understanding.
