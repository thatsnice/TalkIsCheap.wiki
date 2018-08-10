# Objects

- Metric
  - generates Measurements
- Control
  - Makes Changes to a system
- Constraint
  - Expresses/defines a business requirement

TIC automatically adjusts Controls to drive Metrics to satisfy Constraints.

## Metric

- should have parameters
- should have a context
- should have an implementation
- should have minimal, documented side-effects
- should have units
- should have an expected range

Example metric: `uptime | sed 's/.*average: //;s/,.*//'`
  - parameters: none
  - context: a host
  - side effect: will increase load slightly
  - units: runnable processes
  - range: zero to infinity


