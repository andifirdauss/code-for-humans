# Pick a pattern from a concrete pressure

Name the change you expect to make **today**. Start with a direct call or a small conditional. Use the project's existing pattern if it already solves the problem.

| Pattern | A reason to use it | A reason to stop |
| --- | --- | --- |
| Factory | Creating a shipping client requires selecting validated credentials and settings per carrier. | A constructor already describes the only valid setup. |
| Strategy | Retail and wholesale pricing implement different policies behind one decision. | One threshold differs; a named value is sufficient. |
| Adapter | A carrier returns weight in grams; the domain promises kilograms. Convert once at the boundary. | Two layers pass through the same types and semantics. |
| Repository | A domain operation always loads an aggregate under a particular tenant and consistency rule. | A generic CRUD wrapper duplicates the data access API. |
| Decorator | Several senders need the same timing measurement without changing their contract. | Existing instrumentation already records the operation. |
| Mediator | Many entry points share a request pipeline with consistent validation and dispatch. | A single caller becomes harder to trace through hidden handlers. |

**Worked decision.** Carrier A quotes per kilogram. Carrier B accepts grams. For a parcel of 1.25 kg, a boundary adapter sends 1,250 g to B. The pricing strategy stays unchanged until rates actually differ. Verify that a rejected weight is not silently rounded, timeouts still propagate, and the adapter does not submit twice. A name is not justification for a new dependency.
