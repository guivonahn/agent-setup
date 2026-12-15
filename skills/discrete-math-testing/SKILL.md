---
name: discrete-math-testing
description: Implement and validate repository verification suites using contractual domains, exhaustive enumeration, formal methods, state models, property-based testing, and mutation checks. Use for mathematically driven testing, specification verification, or strengthening behavioral coverage across layers.
---

# Discrete Math Testing

Implement, run, and report executable verification in the target repository. Express each requirement as a quantified predicate such as `∀ x ∈ D, P(f(x), x)`. Keep claims scoped to the inputs, traces, implementations, and environments actually checked.

## 1. Establish scope and authority

Identify the target repository and preserve existing changes. Survey the repository before writing tests. Map public interfaces, architecture and integration boundaries, static and runtime types, validation and serialization, business rules, database schemas and constraints, stateful and asynchronous workflows, external contracts, auth rules, existing tests, and CI. Trace each in-scope requirement from entry point to observable outcome. Record applicable layers, omissions, and reasons. Ask for the repository path if several candidates exist and none is selected.

Draw requirements from approved specifications, protocol standards, public contracts, and documented acceptance criteria. Link each modeled requirement to its source and revision. Record conflicts or undocumented behavior as unresolved, and label any inference explicitly. Run checks supported by established contracts while ambiguity is resolved.

## 2. Define the model and oracle

For each modeled interface define the input universe `D`, valid subset `V`, invalid subset `I = D ∖ V`, output domain `R` (including documented failures), and function or relation `f: D → R`. Specify preconditions, postconditions, invariants, equivalence classes, boundaries, and expected error effects. Include initial state, actions, and environment in `D` when they affect outcomes.

- Form independent combinations with `D = D₁ × … × Dₙ` and document `|D| = ∏ |Dᵢ|`. For dependent inputs, state the constraints and count feasible combinations where possible. Keep invalid inputs and forbidden actions in explicit rejection domains. Verify the error outcome and required lack of side effects.
- For conditionals, derive a decision table with every feasible truth assignment. Explain infeasible rows. Keep feasibility separate from contract validity.
- For workflows, state initial states, reachability, transition guards, allowed and forbidden transitions, and invariants after each action. Bound trace length and scheduling explicitly when exploration stops short of closure.
- Build the oracle from definitions, decision tables, a separately derived reference model, protocol rules, or justified metamorphic relations. Avoid calling production validators or business logic to generate expected outcomes or filter test inputs. Use algebraic properties only where the contract warrants them. Combine properties with direct checks where several incorrect implementations could satisfy the same law.

## 3. Choose and implement verification

Use complete enumeration for tractable finite domains. Otherwise consider sound symbolic, SMT/SAT, or model-checking evidence, then bounded exhaustive search, constraint-aware combinatorial coverage, seeded property-based testing with shrinking, and partition or boundary tests. Use examples for specific regressions. Combine methods where they check different parts of a contract. Document why stronger coverage is infeasible for each remaining region. For formal claims, record assumptions, solver outcome, abstractions, and the link between the verified model and production code. Treat timeouts and unknown solver results as unresolved.

Reuse the repository's stack and runner. Add a dependency only if it materially improves verification. Implement reusable generators, decision tables, state model drivers, or quantified assertions where they reduce repetition. Enumerate deterministically, report the exact failing input and invariant, and retain seeds and minimized counterexamples. Check generator completeness against independently computed counts or sets. Track distinct inputs separately from attempts, repeated runs, and assertion totals.

Implement checks at all applicable layers within scope. Assess static types, runtime validation, unit and component behavior, schema and contracts, integration, database, API, system, end-to-end, and acceptance behavior. Exercise representative cross-layer paths through normal entry points and verify that accepted or rejected values preserve their semantics across validation, logic, serialization, persistence, and retrieval. Evaluate property testing, mutation, fuzzing, defensive security checks, concurrency, performance and load, resilience and fault injection, and regressions. Use explicit interleavings or controlled scheduling where possible and report the schedules covered.

Use isolated fixtures, disposable services, and dedicated test databases. Check effective targets before setup, writes, teardown, load, or fault injection. Block any stage that could hit development or production state and continue safe stages. Document reproducible commands and integrate fast and expensive checks into appropriate CI jobs or triggers. Surface genuine failures without weakening assertions or changing production behavior. Preserve evidence and report suspected production defects separately.

## 4. Challenge the suite and report

Run applicable mutations or isolated fault substitutions against the same checks used for real behavior. Cover comparisons, off-by-one errors, inverted predicates, missing validation or constraints, wrong return values, invalid transitions, authorization guard removal, duplicate handling, and error handling where they apply. Keep faults in disposable test harnesses or isolated copies. Verify the baseline, record which requirement kills each mutant, and separate surviving, demonstrably equivalent, and unclassified mutants. A broken harness or non-compiling mutant does not establish detection of a behavioral fault.

Read [evidence and deliverables](references/evidence.md) when creating the specification, traceability matrix, or final report. Run all safely executable stages and record observed results. Continue through recoverable failures. Stop a stage only for a concrete blocker, preserve its evidence, and finish independent checks.
