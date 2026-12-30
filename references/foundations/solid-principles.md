# SOLID as diagnostic questions

Use the principle that explains a real problem. Don't add five layers to demonstrate five principles.

| Question | Example and smallest useful change |
| --- | --- |
| Single responsibility: what changes for different reasons? | Payroll rounding changes by policy; payslip layout changes by presentation. Keep calculation separate from rendering. |
| Open/closed: which behavior actually varies? | Two carriers have different pricing policies. Isolate their rules if a growing switch is repeated. One carrier with a flat fee needs only a calculation. |
| Liskov substitution: what may a caller rely on? | A reservation must hold stock or return a refusal. A replacement that reports success without holding stock breaks that promise. Test the same contract for both. |
| Interface segregation: what does this client need? | A balance viewer needs a balance lookup, not transfer rights. Narrow its dependency; enforce authorization independently. |
| Dependency inversion: who owns the decision? | Keep eligibility in billing, not in a mail provider. Pass the decision to the notifier; add a boundary only if it isolates real volatility or effects. |

**Check the tradeoff.** A single payroll formula and a single format can be two plain functions. With gross pay 1,000 and deductions 125, both print and email must show 875. Changing the template should not require rerunning a payment. If a new interface only mirrors a concrete class, identify the actual second behavior or leave it out.
