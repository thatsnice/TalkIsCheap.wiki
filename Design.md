# Objects

- Metric
  - generates Measurements
- Control
  - Makes Changes to a system
- Constraint
  - Expresses/defines a business requirement

TIC automatically adjusts Controls to drive Metrics to satisfy Constraints.

- authz: User, Group, Role
- resource: Host, Link, Service

## Metric

- must have a version
- must have a name
- should have parameters
- should have a context (host, switch, user, group, ...)
- should have an implementation
- should have minimal, documented side-effects
- should have units
- should have an expected range

Example metric: "one minute load average"
  - parameters: none
  - context: a host
  - implementation: `uptime | sed 's/.*average: //;s/,.*//'`
  - side effect: will increase load slightly
  - units: runnable processes
  - range: zero to infinity

## Control

## Constraint
