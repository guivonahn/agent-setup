# Evidence and deliverables

Keep the evidence in the repository's existing documentation and test structure. Combine documents when that improves maintainability.

1. Record the mathematical verification specification and domain and invariant inventory. Assign stable requirement and domain IDs. Include the source, observable result, and the relation between model and implementation.
2. Maintain a requirement-to-test traceability matrix. Map requirement ID and source to domain and invariant IDs, test location, layer, method, and observed outcome or gap. Map a cross-layer contract to each boundary exercised.
3. Deliver executable checks and reusable input and state generators. Document the exact commands for local and CI use, required tool versions, seeds, service isolation, and fast and comprehensive profiles. Integrate those profiles with the project's CI.
4. Publish a final verification report with the revision, environment, commands run, exit outcomes, actual counts, mutation results, and defects. Distinguish local results from CI executions and isolated contract doubles from actual service integrations.

For each domain, include the mathematical definition, total cardinality or why it is unknown, intended verified subdomain and cardinality, observed distinct cases executed, passing and failing cases, method, bounds, assumptions, counterexamples, and unverified regions. Define the identity of a distinct case. For traces, say whether it is an input, a state/action pair, an event sequence, or a schedule. Report discrepancies between intended and observed counts, including interrupted runs. For proof-only results, report concrete executions separately from logically covered cases. Describe computational limits with measurements where feasible. Where a claim depends on conformance of an abstraction to production behavior, state the abstraction boundary and what corroborates that link.

| Result | Evidence needed |
| --- | --- |
| Exhaustively verified | Every element of the stated complete finite domain executed and satisfied the predicate. Show completeness of enumeration. |
| Formally proven under stated assumptions | A sound proof establishes the proposition for the stated model. Identify the proof, assumptions, and implementation correspondence. |
| Bounded verification | All elements of an explicitly restricted domain or all traces under a stated bound were checked. Give the remainder. |
| Sampled verification | A subset was checked. Record distinct cases, seed or selection rules, and any demonstrated combinatorial obligations. |
| Failed verification | A counterexample violates an authoritative requirement. Record exact replay and attach the smallest confirmed witness when available. |
| Blocked verification | A prerequisite prevented execution or a decision. Name the blocker and report any partial results. |
| Unverified | Evidence is absent for the stated region. Describe the region and reason. |

For mutation results, report killed, surviving, equivalent, unclassified, and invalid mutants separately. Justify equivalence with respect to the documented domain and observables. If you report a mutation score, state the denominator and exclusions. Quantify domain, logical, and transition coverage where measurable. Keep line coverage supplementary.
