# Logging · Comparison and revision

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2426a0-32ac-8327-9b2a-e1e8714f1587) · [Interaction index](../README.md)

> [Manual specification (A)](../../Designer/Logging.md) · [Generated specification (B)](../../Assistant/Logging.md) · [Combined specification](../../Combined/Logging.md)

## User

I'm designing an app using Daniel Jackson's Concept Design theory, introduced in his book "The Essence of Software". How would you rate the following two alternative specifications of a Logging concept? Give clear reasons why you prefer one to the other, and if none is ideal how would you combine or improve them. For more information about Concept Design see <https://61040.github.io/fa26/resources/>.

A)

**# Logging**

**## Purpose**

Preserve a dated history of events.

**## Principle**

If you record an event it remains in the log forever.

**## Types**

```types
external Event
  The event being recorded.
```

**## State**

```state
a set of Entries with
  a Event
  a loggedAt DateTime
```

**## Actions**

```actions
log(event: Event) : returns (entry: Entry)
  then
    create a new entry with the given event and loggedAt now
    returns entry
```

B)

**# Logging**

A proposed specification using the supplied `[concept-definition guidance]\\([[https://61040.github.io/fa26/background/defining-concepts/\](https://61040.github.io/fa26/background/defining-concepts/)](https://61040.github.io/fa26/background/defining-concepts/]\(https://61040.github.io/fa26/background/defining-concepts/\))), [specification conventions]\\([[https://61040.github.io/fa26/background/specifying-concepts/\](https://61040.github.io/fa26/background/specifying-concepts/)](https://61040.github.io/fa26/background/specifying-concepts/]\(https://61040.github.io/fa26/background/specifying-concepts/\))), [state notation]\\([[https://61040.github.io/fa26/background/specifying-concept-state/\](https://61040.github.io/fa26/background/specifying-concept-state/)](https://61040.github.io/fa26/background/specifying-concept-state/]\(https://61040.github.io/fa26/background/specifying-concept-state/\))), and [independence criteria]\\([[https://61040.github.io/fa26/background/flaws-in-concept-definitions/\](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)](https://61040.github.io/fa26/background/flaws-in-concept-definitions/]\(https://61040.github.io/fa26/background/flaws-in-concept-definitions/\))).`

**## Purpose**

Preserve a dated history of events.

**## Operational principle**

If events are recorded with their occurrence dates, then requesting the history later returns every recording with its original event and date, in chronological order. Recording further events preserves the earlier recordings.

**## Types**

```text
types
  external Event
    // An opaque event identity; no event attributes are assumed.

  Entry
    // Internal individual type: a distinct recording created by Logging.

  DateTime
    // Built-in value type, interpreted as an absolute instant.

  HistoryItem = (entry: Entry, event: Event, occurredAt: DateTime)
    // Composite output value, containing identities and a date.
```

**## State**

```text
state
  a seq of Entries with
    an event Event
    an occurredAt DateTime

  Rule: Initially, Entries is empty.
  Rule: Each Entry appears exactly once in Entries.
  Rule: Sequence position represents recording order, not occurrence date.
```

**## Actions**

```text
actions
  record(event: Event, occurredAt: DateTime): returns (entry: Entry)
    where true
    then
      create a fresh Entry entry
      associate entry with the supplied event and occurredAt
      append entry to Entries
      leave all existing entries and their associations unchanged
      return entry

  history(): returns (items: seq of HistoryItem)
    where true
    then
      return exactly one HistoryItem for each entry in Entries,
        containing that entry and its associated event and occurredAt
      order items by occurredAt, earliest first
      break equal-date ties by position in Entries
      leave state unchanged
```

Each call to `record` creates a distinct entry, including calls with identical inputs. The supplied date denotes when the event occurred; late recordings may therefore carry earlier dates. Recorded entries and their associations are permanent.

## Assistant

**I prefer A as the starting point for a general-purpose Logging concept, but I would borrow some of B’s precision and its stronger operational principle.**

My ratings, using the [MIT 6.1040 Concept Design guidance](https://61040.github.io/fa26/resources/) and my own numerical scale, would be:

| Criterion | A | B |
| --- | --- | --- |
| Purpose | 7/10 | 7/10 |
| Operational principle | 6/10 | 9/10 |
| Concept independence | 10/10 | 10/10 |
| State specification | 8/10 | 9/10 |
| Action specification | 9/10 | 7/10 |
| Simplicity and abstraction | 10/10 | 6/10 |
| **Overall** | **8/10** | **7.5/10** |

B is more explicit, but some of that explicitness introduces unnecessary complexity. More importantly, the two specifications describe subtly different functionality.

#### 1. The most important difference is semantic

Consider the following scenario:

- An event X occurs at 10:00 and is recorded at 10:05.
- An event Y occurs at 09:00 but is only recorded at 10:10.

The resulting histories would be:

|  | A | B |
| --- | --- | --- |
| First entry when sorted by timestamp | X — 10:05 | Y — 09:00 |
| Second entry when sorted by timestamp | Y — 10:10 | X — 10:00 |
| Meaning of timestamp | Recording time | Occurrence time |
| Who determines the timestamp? | Logging | The caller |
| Can a later recording appear earlier in the displayed history? | Normally no | Yes |

A answers **“What was recorded, and when?”**

B answers **“What happened, and when was it reported to have happened?”**

These are both legitimate requirements, but they have different implications.

For a conventional application log, I prefer A. For a medical history, personal journal or historical timeline, I would probably prefer B.

This distinction should be resolved through the purpose of the concept.

#### 2. Purpose

Both specifications have the same purpose:

> Preserve a dated history of events.

This is reasonably good. It is concise, singular, generic and understandable.

However, Jackson's guidance recommends that a purpose express the need being satisfied and provide a criterion against which the design can be evaluated. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

I would improve it slightly.

**For A**

> Enable retrospective examination of which events were recorded and when.

**For B**

> Enable reconstruction of the chronology of past events.

These formulations expose the underlying design decision. They also help determine whether recording time or occurrence time belongs in the state.

#### 3. Operational principle

**B is considerably better here.**

A's principle:

> If you record an event it remains in the log forever.

This expresses an important persistence guarantee, but it does little to explain how the concept fulfills its purpose.

In particular, it doesn't mention:

- The date associated with the recording.
- The relationship between multiple recordings.
- The benefit of being able to examine the history subsequently.

Jackson's operational principle is intended to provide an archetypal scenario demonstrating how a concept delivers its value. Sometimes multiple occurrences of an action are necessary to demonstrate that value. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

B achieves this much more successfully, although I would simplify its wording.

My proposed principle for A would be:

> If you log an event and subsequently log another, you can always see both events in the order they were logged, together with the time each was logged.

This communicates persistence, ordering, dating and subsequent observation in a single scenario.

#### 4. Types

**A is better.**

A declares:

```text
external Event
```

B additionally declares `Entry`, `DateTime` and `HistoryItem`.

Most of this is unnecessary under the course's specification conventions.

| Type | Assessment |
| --- | --- |
| `Event` | Necessary external type. |
| `Entry` | Implicitly introduced by the state declaration and created by Logging. |
| `DateTime` | Already a primitive type in Simple State Form. |
| `HistoryItem` | Unnecessary if the history is expressed through observable state or a query with named outputs. |

The course's state notation explicitly supports primitive date types, internal individuals and ordered collections. [6.1040 Software Design +1](https://61040.github.io/fa26/background/specifying-concept-state/)

I would retain A's types section, possibly with B's useful clarification about the opacity of `Event`.

##### An important issue affecting both specifications

An external `Event` represents an **identity**. It does not carry its attributes with it. This is fundamental to concept independence in Jackson's theory. [6.1040 Software Design](https://61040.github.io/fa26/background/defining-concepts/)

Consequently, neither specification guarantees preservation of the historical contents of an event.

Suppose an event has a description that is subsequently modified or deleted elsewhere. Logging still remembers the event's identity, but it cannot reconstruct its original description.

If preserving that description is essential, it should be supplied explicitly as a value when logging and stored in the entry.

This is a potentially more significant design issue than most of the differences between A and B.

#### 5. State

**B is slightly better, assuming recording order matters.**

A uses:

```text
a set of Entries with
  an Event
  a loggedAt DateTime
```

B uses:

```text
a seq of Entries with
  an Event
  an occurredAt DateTime
```

The advantage of a sequence is that two entries can have identical timestamps while retaining an unambiguous recording order.

A set is perfectly adequate if that distinction is irrelevant.

Importantly, **A already supports repeated recordings of the same event**, even with identical timestamps. Each invocation creates a distinct `Entry` individual. A set of entries does not imply uniqueness of their associated events or timestamps.

I would adopt B's sequence but remove its redundant rules.

```text
a seq of Entries with
  an Event
  a loggedAt DateTime
```

The course's Simple State Form explicitly supports this notation. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concept-state/)

The initial empty state can be stated separately. Appending a fresh entry on every invocation establishes both its uniqueness and the meaning of its position.

#### 6. Actions

**This is where I most strongly prefer A.**

##### Is A missing a history action?

Surprisingly, **no**.

This is an important distinction between Concept Design and conventional interface design.

In Jackson's approach, concept state is observable at the design level. There is no requirement to define accessor operations for every observation that a user or another part of the application might make. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

In fact, the course's document on [Flaws in concept definitions](https://61040.github.io/fa26/background/flaws-in-concept-definitions/) specifically identifies presenting queries as actions as a common mistake. [6.1040 Software Design](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

B's `history()` is a query because:

- It has no precondition.
- It does not change state.
- Its execution has no independent significance to the concept.
- Its sole purpose is to obtain information.

If you want to specify it explicitly, the course conventions suggest something like:

```text
_history(): many (entry: Entry, event: Event, loggedAt: DateTime)
  Returns one result for each entry, in recording order.
```

I would include this only if specifying queries is useful at your current stage of development.

##### B also contains unnecessary specification detail

For example:

```text
where true
```

adds no information.

Likewise:

```text
leave all existing entries and their associations unchanged
```

is generally unnecessary because the specification conventions include an implicit frame condition. State that an action does not change explicitly is assumed to remain unchanged. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

These statements are harmless individually, but collectively they make the essential behavior harder to identify.

---

### My recommended specification

Assuming you want a conventional, permanent, append-only application log, I would combine the two specifications as follows.

### Logging

#### Purpose

Enable retrospective examination of which events were recorded and when.

#### Principle

If you log an event and subsequently log another, you can always see both events in the order they were logged, together with the time each was logged.

#### Types

```types
external Event
  The event being recorded.
```

#### State

```state
a seq of Entries with
  an Event
  a loggedAt DateTime
```

#### Actions

```actions
log(event: Event): returns (entry: Entry)
  then
    create a new entry with the given event and loggedAt now
    append the entry to Entries
    return entry
```

#### Notes

- Initially, the sequence of entries is empty.
- Each invocation of `log` creates a distinct entry, even when the same event is logged repeatedly.
- `loggedAt` denotes the time at which the entry was created.
- Entries are permanent and cannot be modified or removed.

---

#### What if occurrence time also matters?

If your application needs to distinguish when something happened from when it was recorded, I would extend the recommended specification to preserve both.

```state
a seq of Entries with
  an Event
  an occurredAt DateTime
  a loggedAt DateTime
```

```actions
log(event: Event, occurredAt: DateTime): returns (entry: Entry)
  then
    create a new entry with the given event and occurredAt
      and loggedAt now
    append the entry to Entries
    return entry
```

This allows the same history to be examined in two meaningful ways, without losing information about late recordings.

I would introduce this additional timestamp only if there is an actual requirement for it.

#### Final assessment

A's greatest strength is its **economy of expression**. B's greatest strength is its **attention to behavioral precision**.

The ideal specification should achieve both.

In particular, I would retain:

| From A | From B |
| --- | --- |
| Minimal type declarations | A more explanatory operational principle |
| Automatic timestamping | Explicit recording order |
| A single state-changing action | Clarity about repeated recordings |
| Concise action effects | Distinction between events and entries |

My main recommendation is to **preserve A's level of abstraction while incorporating B's meaningful behavioral distinctions**. A good concept specification should make every consequential design decision explicit while leaving as little incidental complexity as possible.
