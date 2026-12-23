# Overlapping regions and the visitor map

[Original conversation](https://chatgpt.com/share/e/6b2ba4c3-9e24-8327-b2ec-0140215fbece) · [Interaction index](../README.md)

> The shared conversation starts during a discussion of pending reactions. Earlier messages are outside this snapshot.

> [User requests](../../Combined/Requesting.md) · [Final BNP design](../../Combined/BNP.md)

## 1. User

even if cascading is not instant, the invariant about beacons would still be "roughly" true, right? Would there be  liveness problems, with scheduled actions that can no longer execute?

## 2. Assistant

**Yes, with short, bounded cascade delays, the displayed state would usually be close to the intended state.** Without a delay bound, “roughly true” has no guaranteed meaning. Expired beacons still become inactive on time, regardless of when system cleanup runs.

**And yes: permanently disabled pending actions can cause a liveness problem.** For example:

1. A reaction schedules `withdraw(b)` while `b` is active.
2. Before it executes, `b` reaches its expiration.
3. `withdraw(b)` is now disabled permanently—even though the deferred system action has not removed `b`.

Likewise, a pending `drop(..., expiration)` becomes permanently disabled once that expiration passes.

If settlement requires every scheduled action to execute, the cascade can then remain unfinished indefinitely. Since new user and system actions require settlement, they are blocked too. An acyclic reaction graph alone does not guarantee progress.

An explicit rule could resolve this:

> Retire pending beacon actions that have become permanently disabled by expiration.

Under the disjoint-region design, retiring those actions is safe for the beacon invariant: an expired sighting requires no active beacon, and an expired beacon is already invisible. Assuming the remaining reactions finish, the **exact settled-state invariant can still hold**, not merely an approximation.

So there are two separate concerns: temporary display lag during a cascade, and whether obsolete pending work can prevent the cascade from settling.

## 3. User

ok, it seems that using the Beaconing concept is the source of all problems. If we don't use it and instead assume that visible sightings are a view of the global state would all problems disappear?

## 4. Assistant

**Yes—the beacon expiration and synchronization problems disappear if visible sightings are a derived view. Overlapping regions then work with the original Thresholding concept.**

Define visibility at the application level:

```text
visible(entry) =
  entry is in Logging.Entries
  and Logging.loggedAt(entry) + 24h > now
  and for every area a monitored by Thresholding:
    contains(a, Logging.event(entry).position)
      implies Thresholding.status(a) = NOT_MET
```

This gives the desired behavior directly:

- Sightings disappear from the view after 24 hours, without an expiration action.
- A full region hides every sighting inside it, including overlapping areas.
- A sighting becomes visible again when every containing region is OK, provided it remains recent.
- Logging retains every sighting permanently.

There are **no pending drops or withdrawals**, so neither expired action preconditions nor duplicate withdrawals can block settlement. Neither frozen logical time nor expiration slack is needed for visibility. Thresholding still owns the capacity decisions; the view reads its statuses.

Some conditions remain:

- Keep serialized requests so track creation and count propagation remain consistent.
- Region counts and threshold statuses still need their existing synchronization reactions. During a cascade, statuses may temporarily be outdated; your settled-state requirement already allows this.
- Evaluate the view on a consistent state snapshot, and refresh the displayed map when state or time changes.

The view belongs to the **application composition**, so individual concepts remain independent.

This is a simpler fit for these requirements: visibility is completely determined by the log, threshold statuses, and time. Maintaining a separate collection of beacons duplicates information that can be derived.

## 5. User

give me this final design in md format

## 6. Assistant

[BNP-reactions.md](../../Combined/BNP.md) — final design with derived visibility, overlapping regions, 13 reactions, and validation notes.
