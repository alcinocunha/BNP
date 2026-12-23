# Beaconing · Specification

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23c7c0-c220-8326-bbdf-298f537aa38e) · [Interaction index](../README.md)

## User

I'm designing a app with the Concept Design methodology first proposed by Daniel Jackson's in his book "The essence of software". I want you to specify a reusable concept Beaconing whose purpose is to "To draw attention to a subject in a position for a limited time." For more information about how to specify a concept check https://61040.github.io/fa26/background/defining-concepts/, https://61040.github.io/fa26/background/specifying-concepts/, https://61040.github.io/fa26/background/specifying-concept-state/ and https://61040.github.io/fa26/background/flaws-in-concept-definitions/. Return a markdown with the purpose, operational principle, types (including external types), state, and actions, each in a separate section. Use code blocks for the types, state, and action specifications.

## Assistant

### Beaconing

This design uses the supplied state notation and `where`/`then` action contracts. [6.1040 Software Design +1](https://61040.github.io/fa26/background/specifying-concept-state/)

#### Purpose

To draw attention to a subject in a position for a limited time.

#### Operational principle

If you *start* a beacon for a subject at a position for a chosen duration, an attention cue for that subject becomes available at that position immediately. When the duration elapses, the beacon *expires* automatically and that cue ceases.

The surrounding application presents active beacons as perceptible cues.

#### Types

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

#### State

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

#### Actions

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

---

**File shown in the chat** · `Beaconing(3).md` · [Generated Beaconing specification](../../Assistant/Beaconing.md)
