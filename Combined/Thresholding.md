# Thresholding

## Purpose

Enable timely reactions to threshold crossings without requiring continuous attention or repeated reactions to an unchanged condition.

## Operational principle

If you start monitoring a quantity against a maximum threshold, the first observation establishes its status. If the quantity subsequently exceeds the threshold, a crossing is reported. Further observations above the threshold produce no additional crossing reports. When the quantity returns within the threshold, a crossing in the opposite direction is reported.

A minimum threshold works analogously.

## Types

```text
external Quantity
  The identity of a quantity being monitored.

Comparison is AT_LEAST or AT_MOST

Status is UNKNOWN or MET or NOT_MET
```

## State

```text
a set of Quantities with
  a threshold Number
  a comparison Comparison
  a status Status

Rule: Initially there are no monitored quantities.

Rule: A value satisfies an AT_LEAST threshold
      when it is greater than or equal to the threshold.

Rule: A value satisfies an AT_MOST threshold
      when it is less than or equal to the threshold.

Rule: Status is UNKNOWN until the first observation.
```

## Actions

```text
start(q: Quantity, t: Number, c: Comparison)
  where q is not monitored
  then
    add q to the monitored quantities
    set its threshold to t
    set its comparison to c
    set its status to UNKNOWN

observe(q: Quantity, v: Number)
  : returns (status: Status, crossed: Flag)
  where q is monitored
  then
    let previous be the status of q

    set the status of q to MET if v satisfies
    its threshold and comparison, and NOT_MET otherwise

    return the new status of q and crossed true
    if previous is not UNKNOWN and differs from
    the new status, and crossed false otherwise

stop(q: Quantity)
  where q is monitored
  then
    remove q from the monitored quantities
    and discard its associated state
```

## Notes

- Each quantity has one fixed threshold and comparison per monitoring period.
- Observations and thresholds must use compatible units.
- The first observation establishes the status without reporting a crossing.
- Stopping and restarting monitoring establishes a new monitoring period.
- The production of observations and communication of changes are coordinated externally through synchronizations.
