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

## All objects

- must have
  - a name
  - a version
  - one or more ISO OSI "7 layer burrito" model layers they touch. Some will
    vary by class (all Users are Application layer) some will vary by instance
    (Metrics may measure any layer or even several).

## Metric

- should have parameters
- should have contexts (host, switch, user, group, ...)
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
