---
title: Benchmarks
layout: default
---

# Benchmarks

The benchmark section is organised around three connected resources:

- **Models**: benchmark specifications and their current review state
- **Simulators**: platforms suitable for reference implementations and comparative runs
- **Papers**: background literature, methodology, and benchmark-related publications

## Benchmark submission lifecycle

OpenAB treats benchmark design as a staged process. Early submission is encouraged because discussion and review usually improve the specification.

### Stage 1: proposal / under submission

To submit a benchmark model, contact the maintainers or open a GitHub pull request with the specification material.

At minimum, a proposed model should include:

1. a high-level model description using text, equations, diagrams, or equivalent formal description
2. enough detail for a reviewer to reproduce the intended model behaviour
3. at least one public reference implementation
4. a validation strategy explaining how implementations can be checked for correctness
5. a description of the scaling dimensions the benchmark is intended to explore

The goal of this stage is not perfection. The goal is to make the model concrete enough for community review and multi-simulator adoption.

### Stage 2: acceptance

For a model to be accepted as an OpenAB benchmark, it should satisfy the proposal requirements and additionally provide:

1. peer review by active OpenAB members
2. reference implementations in at least two simulators or execution environments
3. benchmark documentation and results suitable for publication on this site

## Submitting a new implementation for an existing benchmark

If you are contributing a new implementation of an existing benchmark, include:

1. the implementation source code
2. instructions for building and running it
3. validation notes or evidence that the implementation matches the specification
4. benchmark results in a form that can be reviewed and published

## Preferred contribution path

The most practical workflow for updates is via GitHub pull request so that model text, implementation links, and benchmark notes can be reviewed in public.

If you are unsure where your contribution fits, start by opening an issue or contacting the maintainers.