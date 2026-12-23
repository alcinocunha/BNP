# Thresholding · Specification

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23e2b0-dc54-832c-9027-0d1ae8236242) · [Interaction index](../README.md)

## User

I'm designing a app with the Concept Design methodology first proposed by Daniel Jackson's in his book "The essence of software". I want you to specify a reusable concept **Thresholding** whose purpose is to "Determine whether a monitored quantity meets a given threshold and report the status changes." For more information about how to specify a concept check <https://61040.github.io/fa26/background/defining-concepts/>, <https://61040.github.io/fa26/background/specifying-concepts/>, <https://61040.github.io/fa26/background/specifying-concept-state/> and <https://61040.github.io/fa26/background/flaws-in-concept-definitions/>. Return a markdown with the purpose, operational principle, types (including external types), state, and actions, each in a separate section. Use code blocks for the types, state, and action specifications.

## Assistant

### Thresholding

This proposed specification uses the state and action notation in your references. [6.1040 Software Design +1](https://61040.github.io/fa26/background/specifying-concepts/)

#### Purpose

Determine whether a monitored quantity meets a given threshold and report the status changes.

#### Operational principle

After monitoring a quantity against a minimum threshold begins, an observation below the threshold establishes that it is not met. If a later observation reaches or exceeds the threshold, Thresholding reports a change to met. Further observations at or above the threshold produce no change report. If an observation subsequently falls below the threshold, Thresholding reports a change back to not met. A maximum threshold works analogously, with the comparison reversed.

Observations are supplied explicitly. A change report is an output of the action that establishes the change; application-specific communication can be coordinated with that output externally.

#### Types

```text
external Quantity
  // Identity of a quantity whose values are supplied for comparison.

internal Monitor
  // Individual allocated by this concept for one threshold rule.

Comparison is AT_LEAST or AT_MOST
Status is UNKNOWN or NOT_MET or MET

StatusChange is an immutable value with
  previous: Status
  current: Status
  // previous and current must differ.

// Number is the built-in numeric value type.
// All supplied numbers must be finite. For any given Quantity,
// observations and thresholds must use the same fixed unit and scale.
// optional T means either no value (none) or one value of type T.
```

`Quantity` supplies identity only; its readings are explicit action inputs. Each monitor operates independently, and several monitors may refer to the same quantity.

#### State

```text
a set of Monitors with
  a quantity Quantity
  a threshold Number
  a comparison Comparison
  an optional latest Number

Rule: Initially, there are no Monitors.

Rule: satisfies(v, t, AT_LEAST) means v >= t.
Rule: satisfies(v, t, AT_MOST) means v <= t.

Rule: For each existing monitor m, status(m) is derived as follows:
  UNKNOWN if m has no latest observation;
  MET if its latest observation satisfies its threshold and comparison;
  NOT_MET otherwise.
```

The latest observation is the one most recently accepted by `observe`, in action order. Status is derived rather than stored separately. Equality meets the threshold in both comparison modes.

#### Actions

Actions are atomic. `old(expression)` denotes its value immediately before the action. State not explicitly changed remains unchanged. A present `change` output reports that transition; `none` means no status change occurred.

```text
start(q: Quantity, t: Number, c: Comparison)
  : returns (m: Monitor)
  where true
  then
    create a fresh monitor m
    set its quantity to q, threshold to t, and comparison to c
    leave its latest observation absent
    return m

observe(m: Monitor, v: Number)
  : returns (change: optional StatusChange)
  where m exists
  then
    let before = old(status(m))
    set m's latest observation to v
    let after = status(m)
    return (previous: before, current: after) if before != after,
      otherwise none

revise(m: Monitor, t: Number, c: Comparison)
  : returns (change: optional StatusChange)
  where m exists and
    (t != m's threshold or c != m's comparison)
  then
    let before = old(status(m))
    set m's threshold to t and comparison to c
    let after = status(m)
    return (previous: before, current: after) if before != after,
      otherwise none

stop(m: Monitor)
  where m exists
  then
    remove m and all its associated state
```

Starting establishes `UNKNOWN` without a change report. The first observation reports `UNKNOWN` to either `MET` or `NOT_MET`. Revising a rule immediately reevaluates its latest observation and reports any resulting transition; without an observation, status remains `UNKNOWN`. Stopping ends monitoring without reporting a threshold transition.

---

**File shown in the chat** · `thresholding.md` · [Generated Thresholding specification](../../Assistant/Thresholding.md)
