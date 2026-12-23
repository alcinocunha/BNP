# Thresholding · Comparison and revision

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b24281c-137c-832f-82ea-ca3363de75ec) · [Interaction index](../README.md)

> [Manual specification (A)](../../Designer/Thresholding.md) · [Generated specification (B)](../../Assistant/Thresholding.md) · [Combined specification](../../Combined/Thresholding.md)

## User

I'm designing an app using Daniel Jackson's Concept Design theory, introduced in his book "The Essence of Software". How would you rate the following two alternative specifications of a Thresholding concept? Give clear reasons why you prefer one to the other, and if none is ideal how would you combine or improve them. For more information about Concept Design see <https://61040.github.io/fa26/resources/>.

A)

**# Thresholding**

**## Purpose**

Determine whether a monitored quantity meets a given threshold and report the status changes.

**## Principle**

If you start monitoring a quantity with threshold t and invoke increase t+1 times will get a changed status. If you keep increasing the status will not change, but if you immediately decrease the status changes again.

**## Types**

```types
external Quantity
  The quantity being monitored.

Status is OK or ABOVE
```

**## State**

```state
a set of Monitored Quantities with
  a threshold Number
  an amount Number
  a Status
```

**## Actions**

```actions
start(quantity: Quantity, threshold: Number)
  where
    quantity is not yet in Monitored, threshold is non negative
  then
    add quantity to Monitored with the given threshold, amount 0 and status OK

increase(quantity: Quantity) : returns (changed: Boolean)
  where
    quantity is in Monitored
  then
    add one to the amount of quantity
    if status is OK and amount is above threshold update status to Above and return changed True.
    if status is OK and amount is below or equal to threshold return changed False.
    if status is ABOVE return changed False

decrease(quantity: Quantity) : returns (changed: Boolean)
  where
    quantity is in Monitored and its amount is above 0
  then
    remove one to the amount of quantity
    if status is ABOVE and amount is below or equal to threshold update status to OK and return changed True.
    if status is ABOVE and amount is above threshold return changed False.
    if status is OK return False.

stop(quantity: Quantity)
  where
    quantity is in Monitored
  then
    remove quantity from Monitored
```

**B)**

**# Thresholding**

This proposed specification follows the supplied guidance on `[concept definitions]\([https://61040.github.io/fa26/background/defining-concepts/](https://61040.github.io/fa26/background/defining-concepts/)), [specifications]\([https://61040.github.io/fa26/background/specifying-concepts/](https://61040.github.io/fa26/background/specifying-concepts/)), [state declarations]\([https://61040.github.io/fa26/background/specifying-concept-state/](https://61040.github.io/fa26/background/specifying-concept-state/)), and [common flaws]\([https://61040.github.io/fa26/background/flaws-in-concept-definitions/](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)).`

**## Purpose**

Determine whether a monitored quantity meets a given threshold and report the status changes.

**## Operational principle**

After monitoring a quantity against a minimum threshold begins, an observation below the threshold establishes that it is not met. If a later observation reaches or exceeds the threshold, Thresholding reports a change to met. Further observations at or above the threshold produce no change report. If an observation subsequently falls below the threshold, Thresholding reports a change back to not met. A maximum threshold works analogously, with the comparison reversed.

Observations are supplied explicitly. A change report is an output of the action that establishes the change; application-specific communication can be coordinated with that output externally.

**## Types**

```text
external Quantity
  // An identity for a quantity whose values are supplied for comparison.

internal Monitor
  // An individual allocated by this concept for one threshold rule.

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

**## State**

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

**## Actions**

Actions are atomic. `old(expression)` denotes its value immediately before the action. State not explicitly changed remains unchanged. A present `change` output is the report of that transition; `none` means no status change occurred.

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

Starting establishes `UNKNOWN` without a change report. The first observation reports `UNKNOWN` to either `MET` or `NOT_MET`. Revising a rule immediately reevaluates its latest observation and reports any resulting transition; without an observation, status remains `UNKNOWN`. Stopping ends monitoring without reporting a threshold transition. A reading that leaves status unchanged returns `none`.

## Assistant

**I would rate A 6/10 and B 8/10.** I would use B as the starting point for a reusable `Thresholding` concept, while retaining some of A's simplicity.

My main reservation about A is that it assumes a particular way of producing the quantity being monitored. My main reservation about B is that it introduces several design decisions whose necessity has yet to be established.

There is also a more fundamental issue that both specifications share, which concerns the purpose of the concept.

#### 1. Comparative evaluation

I am using the criteria in MIT's [Concept Design rubric](https://61040.github.io/fa26/rubrics/concept-design/), particularly purpose, independence, precision and appropriate scope. The numerical ratings are my own assessment. [6.1040 Software Design](https://61040.github.io/fa26/rubrics/concept-design/)

| Criterion | A | B | Preferred |
| --- | --- | --- | --- |
| Purpose | 6/10 | 6/10 | Tie |
| Operational principle | 6/10 | 9/10 | B |
| Separation of concerns | 5/10 | 9/10 | B |
| State design | 6/10 | 9/10 | B |
| Action design | 6/10 | 9/10 | B |
| Simplicity | 9/10 | 6/10 | A |
| Reusability | 5/10 | 9/10 | B |
| **Overall** | **6/10** | **8/10** | **B** |

#### 2. Purpose — both can be improved

Both specifications have the same purpose.

> Determine whether a monitored quantity meets a given threshold and report the status changes.

This is reasonably clear, but it primarily describes functionality.

In Jackson's approach, the purpose should explain the need that motivates the concept. It should be specific, need-focused and useful as a criterion for evaluating design decisions. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

I would propose:

> **Purpose**<br>Enable timely reactions to threshold crossings without requiring continuous attention or repeated reactions to an unchanged condition.

This formulation explains why the concept is valuable.

It also distinguishes `Thresholding` from a simple numerical comparison. A comparison can tell you whether a temperature exceeds 30°C. Thresholding allows you to react when it exceeds 30°C, without reacting again every time another reading exceeds 30°C.

**The essential feature of this concept is its memory of a previous condition.**

That is what makes it an interesting behavioral concept in its own right.

#### 3. Operational principle — B is significantly better

##### A

A's principle has the advantage of being concise and describing actual actions.

However, it has three weaknesses.

- It presupposes that quantities start at zero and change in increments of one.
- It assumes that `t` is an integer, although the specification declares it as a `Number`.
- It is ambiguous about when a decrease will cause a status change.

For example, with a threshold of 5, increasing the amount to 8 and immediately decreasing it to 7 will produce no change.

The expression `t+1 times` also makes the principle unnecessarily mathematical and closely tied to the particular counting mechanism.

##### B

B's principle demonstrates the defining behavior much more effectively.

It covers the establishment of a condition, a transition, the suppression of repeated reports and a reverse transition.

These are precisely the kinds of distinguishing behaviors that Jackson's guidance recommends including in an operational principle. The principle should tell an archetypal story that demonstrates why the concept exists. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

I would nevertheless shorten it and move the discussion of external communication into a notes section.

My preferred version would be:

> **Operational principle**<br>If you start monitoring a quantity against a maximum threshold and observe values within the threshold, no crossing is reported. When a subsequent value exceeds the threshold, a crossing is reported. Further values above the threshold produce no additional reports. When the quantity returns within the threshold, a crossing in the opposite direction is reported.

This is sufficient to explain the concept's essential behavior.

#### 4. Separation of concerns — the most important difference

This is the strongest argument for B from a Concept Design perspective.

A combines two potentially independent behaviors.

- **Counting** maintains a quantity through increments and decrements.
- **Thresholding** determines whether a quantity has crossed a boundary.

Consider the following applications.

| Application | How the quantity changes | A | B |
| --- | --- | --- | --- |
| People entering a room | Increments and decrements | Yes | Yes |
| Available parking spaces | Increments and decrements | Yes | Yes |
| Temperature monitoring | Arbitrary decimal readings | Poor fit | Yes |
| Bank balance monitoring | Arbitrary positive and negative changes | Poor fit | Yes |
| Disk utilization | Percentage measurements | Poor fit | Yes |
| Battery level | Periodic measurements | Poor fit | Yes |

There is nothing inherent in thresholding that requires a quantity to change by one, start at zero or remain nonnegative.

B recognizes this by introducing `observe`.

This gives us a potentially useful decomposition.

```mermaid
flowchart TD
    A["Counting"] -->|"Updated count"| T["Thresholding"]
    B["Measuring"] -->|"New measurement"| T
    C["Accounting"] -->|"Updated balance"| T
    T -->|"Threshold crossing"| N["Notifying"]
    T -->|"Threshold crossing"| R["Other application reactions"]
```

The arrows represent possible synchronizations between independent concepts.

Each concept can be understood and reused independently. `Thresholding` need not know how the quantity was produced or what happens when the threshold is crossed.

This is consistent with Jackson's guidance on separating independently reusable behaviors and coordinating concepts through synchronizations. [6.1040 Software Design +1](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

##### An important qualification

I would not automatically introduce a separate `Counting` concept in every application.

If counting has no independent purpose and the application exclusively concerns counting events against a limit, A could be a perfectly reasonable specialized concept, perhaps named `CountMonitoring`.

Concept Design also cautions against fragmentation through excessive decomposition. [6.1040 Software Design](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

The deciding factor is whether counting represents independently useful behavior in your application.

#### 5. State — B is better, but could be simpler

##### A contains redundant state

A declares:

```text
a set of Monitored Quantities with
  a threshold Number
  an amount Number
  a Status
```

But the status is completely determined by the other two values.

```math
status(q)=
\begin{cases}
ABOVE & amount(q)>threshold(q)\\
OK & amount(q)\leq threshold(q)
\end{cases}
```

Consequently, storing it introduces a consistency obligation. Every action that changes the amount must also maintain the correct status.

Jackson explicitly identifies redundant state as a common flaw in concept definitions because it introduces unnecessary invariants. [6.1040 Software Design](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

A could instead declare:

```text
a set of Quantities with
  a threshold Number
  an amount Number

Rule: A quantity is ABOVE when its amount exceeds its
      threshold, and OK otherwise.
```

This would also simplify its actions.

##### B correctly derives status

B avoids that redundancy by storing the latest observation and deriving the status.

It also correctly recognizes that a quantity may have no observation yet.

However, there are two design decisions worth reconsidering.

###### Is a Monitor individual necessary?

B introduces:

```text
internal Monitor
```

This supports multiple independent threshold rules for the same quantity.

For example, a temperature could have three thresholds.

| Monitor | Threshold |
| --- | --- |
| Warning | 70°C |
| Critical | 85°C |
| Emergency | 95°C |

This is a legitimate reason to introduce an internal individual with its own identity and lifecycle.

But if every quantity has exactly one threshold, A's simpler approach is sufficient.

There is also a subtle issue in B. Because observations are supplied to individual monitors, different monitors of the same quantity can have different latest observations. If every reading should apply to every threshold associated with that quantity, I would consider having `observe` take a `Quantity` and evaluate all its monitors.

###### Is the latest observation necessary?

This is a particularly interesting design question.

Suppose thresholds cannot be revised. In that case, the concept only needs to remember the previous status to determine whether a new observation represents a crossing.

It could store:

```text
a set of Quantities with
  a threshold Number
  a comparison Comparison
  a status Status
```

Here the status is **no longer redundant**, because the observation from which it was calculated is no longer stored.

However, if you retain B's `revise` action, storing the latest observation becomes necessary for immediate reevaluation.

For example, suppose the threshold is 10 and the status is `MET`. If the threshold changes to 15, knowing that the previous status was `MET` is insufficient. The previous observation could have been 12 or 18.

This illustrates how the behavior of a concept should determine its state.

#### 6. Actions — B is more expressive

##### A's increase and decrease

A's actions are unnecessarily procedural. Each contains several conditional branches that maintain the status manually.

Even if you retained A's design, both actions could be expressed much more simply.

```text
increase(q: Quantity) : returns (changed: Flag)
  where q is monitored
  then
    increase the amount of q by one
    return whether its status differs from its previous status

decrease(q: Quantity) : returns (changed: Flag)
  where q is monitored and its amount is positive
  then
    decrease the amount of q by one
    return whether its status differs from its previous status
```

With status defined as a derived property, there is no need to specify every combination of status and comparison.

##### B's observe

I strongly prefer this action.

```text
observe(m: Monitor, v: Number)
```

It captures precisely the information that the concept needs from its environment.

I also prefer returning information about the resulting status over returning only a Boolean. This makes synchronization easier because a subsequent reaction can distinguish between entering and leaving a condition.

However, I think B's `StatusChange` composite type may be unnecessary. Named outputs already provide a natural way to express this information.

For example:

```text
observe(q: Quantity, v: Number)
  : returns (status: Status, crossed: Flag)
```

A synchronization can then react to `crossed` being true and `status` being `MET`, without needing to interpret an optional composite value.

#### 7. Two semantic issues that deserve explicit decisions

The two specifications actually define different behaviors in some important respects.

##### Equality at the threshold

A treats equality as acceptable and reports a change when the quantity **exceeds** the threshold.

B allows either a minimum or a maximum threshold.

For a threshold of 5:

| Value | A | B — AT_LEAST | B — AT_MOST |
| --- | --- | --- | --- |
| 4 | OK | NOT_MET | MET |
| 5 | OK | MET | MET |
| 6 | ABOVE | MET | NOT_MET |

A is equivalent to B's `AT_MOST` mode in terms of its boundary, with different status terminology.

Neither interpretation is intrinsically superior. The important thing is to make the meaning of equality explicit.

##### Is the first observation a change?

B explicitly reports the transition from `UNKNOWN` to a known status.

This is internally consistent, but I would question whether it is desirable.

Consider a temperature monitor with a maximum threshold of 30°C.

| Observation | B's report | My preferred behavior |
| --- | --- | --- |
| 20°C | UNKNOWN → MET | Establish baseline |
| 25°C | None | None |
| 30°C | None | None |
| 31°C | MET → NOT_MET | Threshold exceeded |
| 35°C | None | None |
| 29°C | NOT_MET → MET | Returned within threshold |

I would distinguish between **discovering a condition** and **observing a crossing**.

If the purpose is to detect crossings, the initial observation establishes a baseline. No crossing has yet been witnessed.

If the application needs to react immediately to an existing violation, B's behavior may be preferable. This should be a conscious design decision.

#### 8. My proposed specification — C

I would combine A's simplicity with B's separation of concerns and precision.

For this version, I assume one threshold per quantity, fixed during monitoring, with the first observation establishing a baseline.

### `Thresholding`

##### Purpose

Enable timely reactions to threshold crossings without requiring continuous attention or repeated reactions to an unchanged condition.

##### Operational principle

If you start monitoring a quantity against a maximum threshold, the first observation establishes its status. If the quantity subsequently exceeds the threshold, a crossing is reported. Further observations above the threshold produce no additional crossing reports. When the quantity returns within the threshold, a crossing in the opposite direction is reported.

A minimum threshold works analogously.

##### Types

```text
external Quantity
  The identity of a quantity being monitored.

Comparison is AT_LEAST or AT_MOST

Status is UNKNOWN or MET or NOT_MET
```

##### State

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

##### Actions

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

##### Notes

- Observations and thresholds must use compatible units.
- The first observation establishes the status without reporting a crossing.
- Stopping and restarting monitoring establishes a new monitoring period.
- The production of observations and communication of changes are coordinated externally through synchronizations.

---

#### 9. What I would retain from each specification

| Design decision | A | B | Proposed C |
| --- | --- | --- | --- |
| One threshold per quantity | Yes | No | Yes |
| Explicit observations | No | Yes | Yes |
| Supports arbitrary numeric values | No | Yes | Yes |
| Supports minimum and maximum thresholds | No | Yes | Yes |
| Requires a separate monitor identity | No | Yes | No |
| Supports threshold revision | No | Yes | No |
| Remembers latest numerical value | Yes | Yes | No |
| Avoids redundant state | No | Yes | Yes |
| Distinguishes initial unknown status | No | Yes | Yes |
| Reports direction of crossing explicitly | No | Yes | Yes |

I would rate C **9/10 under the stated assumptions**.

If your application genuinely requires multiple thresholds per quantity or revising thresholds while monitoring, I would retain the corresponding parts of B, including its latest observation.

#### Final recommendation

The most important improvement is to distinguish three responsibilities.

- **Counting or Measuring** produces a value.
- **Thresholding** detects a change in whether a condition holds.
- **Notifying** communicates an event to interested parties.

Each can have its own purpose and operational principle, with synchronizations connecting them where appropriate.

My preference for B ultimately comes from its clearer identification of the essential behavior of Thresholding. My preference for C comes from expressing that behavior with fewer assumptions, fewer types and less state.

In the spirit of Jackson's Concept Design, I would start with C and introduce B's additional capabilities only when a motivating scenario justifies them.
