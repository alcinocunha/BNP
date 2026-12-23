# Beaconing · Comparison and revision

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23caf5-c018-8333-9f55-cfa92474151a) · [Interaction index](../README.md)

> [Manual specification (A)](../../Designer/Beaconing.md) · [Generated specification (B)](../../Assistant/Beaconing.md) · [Combined specification](../../Combined/Beaconing.md)

## User

I'm designing an app using Daniel Jackson's Concept Design theory, introduced in his book "The Essence of Software". How would you rate the following two alternative specifications of a Beaconing concept? Give clear reasons why you prefer one to the other, and if none is ideal how would you combine or improve them. For more information about Concept Design see <https://61040.github.io/fa26/resources/>.

A)

**# Beaconing**

**## Purpose**

Draw attention to a subject in a position for a limited time.

**## Principle**

If you drop a beacon the system will automatically expire it when the current datetime reaches its expiration, if the beacon is not withdrawn first.

**## Types**

```types
external Subject
  The subject beacons are drawing attention to.
```

**## State**

```state
a set of Beacons with
  a Subject
  a Position
  an expiration DateTime
```

**## Actions**

```actions
drop(subject: Subject, position: Position, expiration: DateTime) : returns (beacon: Beacon)
  where
    expiration is greater than now
  then
    create a new beacon with the given subject, position, and expiration.
    returns beacon
withdraw(beacon: Beacon) : returns ()
  where
    beacon is in the set of beacons
  then
    remove beacon from the set of beacons.

system expire(beacon: Beacon) : returns ()
  where
    beacon is in the set of beacons and has expiration earlier than now
  then
    remove beacon from the set of beacons.
```

B)

**# Beaconing**

This specification follows the supplied `[concept-definition]\([https://61040.github.io/fa26/background/defining-concepts/](https://61040.github.io/fa26/background/defining-concepts/)), [specification]\([https://61040.github.io/fa26/background/specifying-concepts/](https://61040.github.io/fa26/background/specifying-concepts/)), [state-notation]\([https://61040.github.io/fa26/background/specifying-concept-state/](https://61040.github.io/fa26/background/specifying-concept-state/)), and [modularity]\([https://61040.github.io/fa26/background/flaws-in-concept-definitions/](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)) guidance.`

**## Purpose**

To draw attention to a subject in a position for a limited time.

**## Operational principle**

If you <em>\*start\*</em> a beacon for a subject at a position for a chosen duration, an attention cue for that subject becomes available at that position immediately. When the duration elapses, the beacon <em>\*expires\*</em> automatically and that cue ceases.

The surrounding application presents active beacons as perceptible cues.

**## Types**

```text
external Subject     // opaque identity of the subject of attention
external Position    // opaque identity of a placement or location

// Internal individual type, created by this concept:
Beacon

// Primitive value types:
Number               // durations are measured in seconds
DateTime             // ordered instants; supports addition of seconds
```

`now: DateTime` denotes the current instant on a monotonically advancing time scale. Each action samples it once. Subject and position identities carry no attributes accessible to Beaconing.

**## State**

```text
a set of Beacons with
  a subject Subject
  a position Position
  an expiresAt DateTime

Rule: Initially, Beacons is empty.
Rule: A beacon b is active exactly when b exists and now < expiresAt of b.
Rule: A beacon's subject, position, and expiresAt remain fixed throughout its lifetime.
```

Multiple beacons may share a subject, a position, or both. Activity is derived from existence and the deadline; it requires no stored status flag.

**## Actions**

```text
start (subject: Subject, position: Position, duration: Number)
  : returns (beacon: Beacon)
  where duration is finite and duration > 0
  then
    create a fresh beacon in Beacons
    associate beacon with the supplied subject and position
    set expiresAt of beacon to now + duration seconds
    return beacon

withdraw (beacon: Beacon)
  where beacon exists and beacon is active
  then
    remove beacon from Beacons and remove all of its associations

expire (beacon: Beacon)
  where beacon exists and now >= expiresAt of beacon
  then
    remove beacon from Beacons and remove all of its associations
```

For every existing beacon, `expire` must occur automatically when its deadline is reached, without further user action. A beacon is inactive at the deadline itself.

Each `start` creates an independent beacon, including repeated starts for the same subject and position. Withdrawing or expiring one beacon affects only that beacon. Unmentioned state remains unchanged; actions whose preconditions fail cannot occur.

## Assistant

**I would rate A 6.5/10 and B 8.5/10.** I prefer B as a specification, but would use A as the starting point for the writing style of a third version.

B is more rigorous about the semantics of Beaconing. A is more economical, has better action naming, and comes closer to the level of abstraction I would aim for in a concept specification.

I'm evaluating these against the [MIT 6.1040 concept design rubric](https://61040.github.io/fa26/rubrics/concept-design/), particularly its criteria of purpose, independence, precision and avoidance of unnecessary complexity. The numerical ratings are my own. [6.1040 Software Design](https://61040.github.io/fa26/rubrics/concept-design/)

#### 1. Comparative assessment

| Criterion | A | B | Preference |
| --- | --- | --- | --- |
| Concept name | 9/10 | 9/10 | Equal |
| Purpose | 7/10 | 7/10 | Equal |
| Operational principle | 4/10 | 8/10 | B |
| Types and independence | 7/10 | 9/10 | B |
| State specification | 8/10 | 9/10 | B |
| Action specification | 7/10 | 9/10 | B |
| Temporal semantics | 5/10 | 9/10 | B |
| Simplicity and readability | 9/10 | 6/10 | A |
| Action vocabulary | 9/10 | 7/10 | A |

#### 2. Purpose

Both specifications have essentially the same purpose.

> Draw attention to a subject in a position for a limited time.

This is reasonably good. It is specific, independent of the application, and expresses a single purpose.

However, Jackson's guidance suggests that a purpose should express the **need that motivates the functionality** and provide a criterion against which the design can be evaluated. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

I would consider making the motivation behind the limited lifetime more explicit.

> Draw attention to a subject at a particular position without leaving outdated signals behind.

Or, emphasizing the benefit to the person dropping the beacon,

> Draw temporary attention to a subject at a particular position without requiring someone to remember to remove the signal.

Both make it easier to explain why automatic expiration is fundamental to the concept.

I would also use *at a position* instead of *in a position*.

#### 3. Operational principle

**This is where B makes its most important improvement.**

##### Specification A

> If you drop a beacon the system will automatically expire it when the current datetime reaches its expiration, if the beacon is not withdrawn first.

This explains the lifecycle of a beacon but fails to explain how Beaconing achieves its purpose.

In fact, you could replace *beacon* with *temporary reservation*, *session* or *access token*, and the principle would remain largely applicable.

What happens as a consequence of dropping a beacon that draws attention to something?

A never tells us.

Jackson's operational principle should describe an archetypal scenario that demonstrates how the concept fulfills its purpose and distinguishes it from simpler or related concepts. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

##### Specification B

> If you start a beacon for a subject at a position for a chosen duration, an attention cue for that subject becomes available at that position immediately. When the duration elapses, the beacon expires automatically and that cue ceases.

This is substantially better because it explains the benefit obtained during the beacon's lifetime.

There are nevertheless three things I would improve.

- **`drop` is more evocative than `start`.** It reinforces the spatial metaphor of a beacon.
- **“An attention cue becomes available” is unnecessarily abstract.** I would describe what someone observing that position can perceive.
- **Withdrawal is worth mentioning briefly.** Although the operational principle need not cover every alternative scenario, early withdrawal is a natural part of the metaphor.

My preferred version would be:

> If you *drop* a beacon for a subject at a position, anyone looking there can tell that the subject warrants attention. The beacon *expires* automatically at the chosen time, unless you *withdraw* it sooner.

This tells a complete story in two sentences.

#### 4. Types and independence

B correctly identifies a weakness in A.

A declares `Subject` as external but leaves the nature of `Position` unspecified.

There are two plausible interpretations.

| Meaning of Position | Appropriate representation |
| --- | --- |
| An identifiable place, document location, map feature or other externally managed entity | External individual type |
| A pair of coordinates, numerical offset or other structured value | Value type |

The distinction matters in Concept Design because individuals have identities, whereas values are characterized by their representation and can support operations on their structure. [6.1040 Software Design](https://61040.github.io/fa26/background/defining-concepts/)

Assuming positions are externally supplied identities, I prefer B's decision to declare them external.

However, B goes further than necessary by explicitly declaring `Beacon`, `Number` and `DateTime`.

The course notation already provides primitive types, and the internal `Beacon` type is evident from its state declaration and creation action. [6.1040 Software Design +1](https://61040.github.io/fa26/background/specifying-concept-state/)

I would simply write:

```text
external Subject
external Position
```

Or use the abbreviated notation:

```text
concept Beaconing [Subject, Position]
```

#### 5. State

I actually prefer A's basic state declaration.

```text
a set of Beacons with
  a Subject
  a Position
  an expiration DateTime
```

It is concise, natural and sufficiently expressive.

B's explicit relation names `a subject Subject` and `a position Position` add no information. Simple State Form already provides implicit names for relations of this kind. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concept-state/)

However, B introduces one particularly valuable rule.

> A beacon b is active exactly when b exists and now < expiresAt of b.

**I would retain this rule.** It resolves a subtle but important ambiguity concerning time.

The other additions in B have varying degrees of usefulness.

| Addition in B | My recommendation |
| --- | --- |
| Initially empty set | Keep, although conventional |
| Definition of active | Keep |
| Immutable subject, position and expiration | Omit, already implied by the actions |
| Multiple beacons may share subject and position | Keep as a design note |
| No stored status flag | Omit, evident from the state |
| Unmentioned state remains unchanged | Omit, implicit in the notation |
| Failed preconditions prevent actions | Omit, standard action semantics |
| Monotonically advancing clock sampled once per action | Move to implementation notes if needed |

In particular, Jackson's specification guidance explicitly adopts an implicit frame condition. State that an action does not mention remains unchanged. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

B spends considerable space restating conventions that the notation already provides.

#### 6. Actions and temporal semantics

##### Drop versus start

I prefer `drop`.

The vocabulary forms a coherent metaphor.

- Drop a beacon.
- Withdraw a beacon.
- A beacon expires.

`start` is perfectly valid, but more generic.

##### Expiration versus duration

This is a genuine design decision. Neither alternative is inherently superior under Concept Design.

|  | Absolute expiration (A) | Relative duration (B) |
| --- | --- | --- |
| User intention | Until 17:00 | For 30 minutes |
| Natural application | Events, deadlines, scheduled activities | Temporary signals, alerts, location sharing |
| Action argument | `expiration: DateTime` | `duration: Number` |
| Stored state | Expiration | Calculated expiration |

I would provisionally choose A's absolute expiration because it directly expresses the deadline and avoids introducing a unit convention for durations.

If the intended mental model is dropping a beacon that lasts for five minutes, I would choose B's duration instead.

I would avoid supporting both through separate actions unless there is a behavioral reason to distinguish them.

##### The expiration boundary

A contains a small but genuine inconsistency.

Its principle says the beacon expires when the current time **reaches** its expiration.

Its action requires the expiration to be **earlier than** the current time.

Consider a beacon expiring at exactly 12:00.

| Current time | A permits expiration | B permits expiration | Desired activity |
| --- | --- | --- | --- |
| 11:59:59 | No | No | Active |
| 12:00:00 | No | Yes | Inactive |
| 12:00:01 | Yes | Yes | Inactive |

B correctly resolves this with `now >= expiresAt`.

A also allows an overdue beacon to be withdrawn if the system has yet to remove it. B correctly prevents this by requiring the beacon to be active.

##### Automatic expiration

There is a deeper distinction here between two aspects of expiration.

1. The instant at which a beacon ceases to draw attention.
2. The system action that removes the beacon from the state.

These need not happen simultaneously.

Suppose the system processes expirations every ten seconds. A beacon that expires at 12:00 should cease to be active at 12:00, even if the system removes it at 12:00:07.

Interestingly, Jackson's own `HoldingBooking` example explicitly allows the system to perform its expiration action at the expiration time or shortly afterward, leaving the invocation mechanism outside the concept. [6.1040 Software Design](https://61040.github.io/fa26/background/defining-concepts/)

I would adopt that approach.

I would also retain A's explicit `system` annotation as a useful indication of who performs the action.

#### 7. A more fundamental question about both specifications

**What makes Beaconing different from a collection of expiring associations between subjects and positions?**

Both specifications store essentially the same information. Neither directly specifies how attention is drawn.

B recognizes this through the sentence:

> The surrounding application presents active beacons as perceptible cues.

I think this is an appropriate separation of responsibilities.

Beaconing should determine **what is being signaled, where, and for how long**. The surrounding application can determine how that signal is perceived, whether through a map marker, a highlighted paragraph, a flashing indicator or something else.

This is consistent with Jackson's guidance that an operational principle may assume surrounding behavior while the state and action definitions remain independent of other concepts. [6.1040 Software Design](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

I would nevertheless make the observable meaning of an active beacon explicit, particularly because of the possibility of overlapping beacons.

For example, consider two beacons for the same subject and position.

- Beacon 1 expires at 12:00.
- Beacon 2 expires at 12:30.

At 12:00, the subject should presumably still be marked for attention at that position.

B establishes that the two beacons are independent, but it could make the resulting attention behavior clearer.

#### 8. My proposed specification C

The following combines A's economy and vocabulary with B's stronger semantics. I assume opaque external positions, absolute expiration times and independently created beacons.

### Beaconing

#### Purpose

Draw attention to a subject at a particular position without leaving outdated signals behind.

#### Operational principle

If you *drop* a beacon for a subject at a position, anyone looking there can tell that the subject warrants attention. The beacon *expires* automatically at the chosen time, unless you *withdraw* it sooner.

#### Types

```text
external Subject
  The subject to which attention is drawn.

external Position
  The position at which attention is drawn.
```

#### State

```text
a set of Beacons with
  a Subject
  a Position
  an expiration DateTime

Rule: Initially, there are no beacons.

Rule: A beacon is active exactly when it exists
      and now < its expiration.
```

#### Actions

```text
drop(subject: Subject, position: Position, expiration: DateTime)
  : returns (beacon: Beacon)
  where
    expiration > now
  then
    create a new beacon with the given subject,
      position and expiration
    return beacon

withdraw(beacon: Beacon)
  where
    beacon is active
  then
    remove beacon

system expire(beacon: Beacon)
  where
    beacon exists and now >= its expiration
  then
    remove beacon
```

#### Notes

**Time.** `now` denotes the current instant. The system automatically performs `expire` when a beacon reaches its expiration or shortly afterward. A beacon ceases to be active at its expiration regardless of when it is removed.

**Multiple beacons.** Each drop creates an independent beacon. Multiple beacons may refer to the same subject and position. A subject remains marked for attention at a position while at least one such beacon is active.

**Presentation.** The surrounding application determines how active beacons are made perceptible.

---

#### 9. Why I prefer C

I would rate this version approximately **9.5/10**, subject to confirming the intended semantics of your application.

It preserves the most valuable contributions of each specification.

| From A | From B |
| --- | --- |
| Concise formulation | Explicit external types |
| Spatial metaphor of `drop` | Purpose-oriented operational principle |
| Simple state declaration | Derived definition of activity |
| Explicit system action | Correct expiration boundary |
| Absolute expiration | Independent beacon lifetimes |

The remaining design questions are primarily about the intended product behavior.

- **Identity.** Should repeated drops for the same subject and position create independent beacons or renew an existing beacon?
- **Authority.** Should anyone be able to withdraw a beacon, or only its creator?
- **Time.** Does the user naturally think in terms of a duration or a deadline?
- **Position.** Is a position an external individual or a structured value?

I would resist adding functionality to address these questions until the application requirements justify it.

The most important lesson from comparing A and B is that **precision and verbosity are independent qualities**. B contains several genuinely important improvements, but much of its additional text explains conventions already supplied by Concept Design. The ideal specification makes every consequential design decision explicit while leaving conventional semantics implicit.
