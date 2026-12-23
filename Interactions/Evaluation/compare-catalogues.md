# Comparison of the manual and one-shot catalogues

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23bbe3-ced8-832d-a589-5ab46a6b93d5) · [Interaction index](../README.md)

> [Manual catalogue (Table I)](../../Paper/paper.pdf) · [Sol’s first one-shot catalogue](../OneShot/sol-one-shot-1.md)

## User

I would like to design a app for a nature park (see `https\://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7` for requirements) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). I have the following two proposals of concepts to use (parameters inside square brackets).

A)

Beaconing[Subject], whose purpose is to "Draw attention to a subject in a position for a limited time."

LiveTracking[Entity], whose purpose is to "Allow an entity to share their position with others."

Thresholding[Quantity], whose purpose is to "Determine whether a monitored quantity meets a given threshold and report the status changes."

Logging[Event], whose purpose is to "Preserve a dated history of events."

B)

EventRecording[Reporter, Subject, Location], whose purpose is to "Preserve reports of occurrences so people can consult what happened later."

PositionTracking[Entity, Position], whose purpose is to "Let observers find an entity’s latest known position."

Geofencing[Item, Region], whose purpose is to "Recognize which items lie within designated geographic areas."

Thresholding[Key], whose purpose is to "Recognize when a monitored quantity reaches a configured limit."

TimeWindowing[Item], whose purpose is to "Keep a current collection relevant to a moving period of time."

Sharing[Item, Audience], whose purpose is to "Control which audiences can obtain an item over time."

MapAnnotating[Feature], whose purpose is to "Help people locate and inspect geographically situated information."

Which of these proposals you think is better and why? For more information about Concept Design see `[https\://61040.github.io/fa26/resources/]\(https\://61040.github.io/fa26/resources/)`

## Assistant

**I would choose proposal B as a starting point, but I think the best design lies somewhere between A and B.** Specifically, I would retain four of B's concepts, incorporate some of A's design choices, and express the remaining functionality through synchronizations and queries.

Proposal A has a particularly attractive concept in `Beaconing`, while proposal B has a better decomposition of the geographical and overload-prevention functionality.

#### 1. Evaluation criteria

Following Daniel Jackson's Concept Design theory and the [MIT 6.1040 materials](https://61040.github.io/fa26/resources/), I would evaluate the proposals against four criteria.

- **Cohesion.** Does each concept offer a coherent course of action serving a compelling purpose?
- **Separation of concerns.** Can independently useful behaviors be separated?
- **Completeness.** Does each concept provide a complete behavior that makes sense in isolation?
- **Simplicity of composition.** Can the application requirements be expressed through relatively simple synchronizations between concepts?

The last criterion is particularly important. Excessive synchronization can indicate that a concept has been fragmented, whereas complicated synchronization can also indicate that some meaningful concept is missing. [6.1040 Software Design +2](https://61040.github.io/fa26/background/decomposing-into-concepts/)

Strictly speaking, both proposals are still incomplete concept outlines. Their operational principles, states and actions could substantially influence the evaluation.

#### 2. Comparing the proposals

Having read the [Nature Park Wildlife App requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I would summarize the comparison as follows.

| Functionality | Proposal A | Proposal B | Preference |
| --- | --- | --- | --- |
| Recording sightings | `Beaconing` + `Logging` | `EventRecording` | B |
| Temporary visibility of sightings | `Beaconing` | `TimeWindowing` + `Sharing` | A |
| Tracking vehicles | `LiveTracking` | `PositionTracking` | B, slightly |
| Defining geographical regions | No explicit concept | `Geofencing` | B |
| Counting vehicles inside regions | Implicit | `Geofencing` | B |
| Detecting overload | `Thresholding` | `Thresholding` | A's purpose, B's parameterization |
| Suppressing sightings | Implicit in synchronizations | `Sharing` + synchronizations | B, with reservations |
| Longitudinal data | `Logging` | `EventRecording` | B, slightly |
| Map visualization | Implicit in the UI | `MapAnnotating` | A |
| Conceptual economy | 4 concepts | 7 concepts | A |

#### 3. Analysis of proposal A

##### Beaconing is a very good candidate concept

I particularly like `Beaconing[Subject]`. Its purpose is recognizable, understandable and independent of the nature park domain.

One could give it the following operational principle.

> Someone places a beacon identifying a subject at a geographical position for a specified duration. Others can discover the beacon until it expires, after which it disappears.

This concept could be reused in many applications, including reporting road hazards, temporary points of interest and lost objects.

Furthermore, the geographical and temporal aspects of a beacon naturally belong together. I wouldn't automatically separate them simply because it is possible to do so.

**Decomposition is valuable when it reveals independently meaningful behaviors.** Jackson's approach also recognizes fragmentation as a design flaw. [6.1040 Software Design](https://61040.github.io/fa26/background/flaws-in-concept-definitions/)

However, the overload-prevention requirement introduces an interesting complication.

Consider the following scenario.

| Time | Event | Expected behavior |
| --- | --- | --- |
| 10:00 | A lion is spotted in region R | Visitors can see the sighting |
| 10:15 | R reaches its vehicle limit | The sighting disappears from visitors' maps |
| 10:30 | A leopard is spotted in R | The sighting is recorded but hidden |
| 11:00 | Some vehicles leave R | Both sightings become visible again |
| Next day, 10:00 | The lion sighting reaches 24 hours | It disappears from visitors' maps |

Here I assume that visibility resumes when the region falls below its limit. The requirements leave this particular detail open.

This scenario reveals three independently varying properties of a sighting.

- Whether it has been recorded.
- Whether it is still recent.
- Whether visitors are currently allowed to see it.

A beacon could support this behavior by providing `suspend` and `resume` actions, for example. However, that would require investigating whether these actions fit its original purpose or introduce a separate concern.

##### The biggest weakness of A is the absence of Geofencing

Consider the following requirements.

- Management can define arbitrary geographical regions.
- A vehicle may enter or leave such a region.
- The control centre must know how many vehicles are currently inside it.
- A sighting occurs within zero or more such regions.

Which concept in A is responsible for this behavior?

`LiveTracking` could be extended to handle regions, but tracking positions and recognizing geographical membership are independently useful behaviors.

`Thresholding` could be extended to handle regions, but that would compromise its generality.

Alternatively, geographical calculations could be performed in synchronizations, but then the design would still need somewhere to represent and maintain the management-defined regions.

**I think Geofencing is a genuine missing concept in A.**

##### Logging is appropriate, but perhaps too generic

`Logging[Event]` is a perfectly reasonable concept. However, the requirements explicitly identify historical sightings as valuable information for monitoring animal populations.

These sightings have value independently of whether they were ever made public.

Consequently, I slightly prefer `EventRecording`, provided its behavior supports meaningful historical consultation. It emphasizes that a sighting is a first-class record in the application.

A sufficiently expressive `Logging` concept could achieve the same result.

#### 4. Analysis of proposal B

I think B correctly identifies several independent concerns, but it may take decomposition too far.

##### EventRecording — Keep

This is a good candidate concept with a clear purpose and independent value.

Its operational principle could be:

> A reporter records the occurrence of a subject at a particular location and time. Subsequently, observers can retrieve the record and consult the history of occurrences satisfying particular criteria.

A useful consequence is that the application records every sighting exactly once, independently of its subsequent visibility.

##### PositionTracking — Keep

I slightly prefer B's formulation to A's `LiveTracking`.

A emphasizes the entity's intention to share its position. B emphasizes the observer's ability to locate the entity.

The latter corresponds more closely to the control centre's purpose. Vehicles are tracked so that management can locate them and determine regional occupancy.

##### Geofencing — Definitely keep

This is, in my opinion, B's most important contribution.

I would consider slightly revising its purpose.

**Geofencing[Item]**

*Purpose:* Allow observers to determine which items are present within geographical boundaries and recognize changes in their presence.

*Operational principle:* An observer defines a geographical region. As items change position, the observer can determine which ones enter, remain within or leave that region.

Possible actions and queries include:

- `defineRegion(boundary)`
- `removeRegion(region)`
- `updatePosition(item, position)`
- `removeItem(item)`
- `_itemsInside(region)`
- `_regionsContaining(position)`

The last query is especially interesting because it allows the same geographical boundaries to be used for both vehicle occupancy and sighting visibility.

I would make `Region` an internally created type if this concept owns the definition of regions.

##### Thresholding — Keep, with A's purpose

I prefer A's purpose because it explicitly mentions **status changes**. This gives the concept more interesting behavior than merely evaluating a numerical comparison.

I would combine it with B's parameterization.

**Thresholding[Key]**

*Purpose:* Determine whether monitored quantities have reached configured limits and report changes in their status.

*Operational principle:* A limit is configured for a key. As successive measurements are supplied, the concept recognizes when the quantity reaches or exceeds the limit and when it subsequently falls below it.

In this application, `Key` would be instantiated with `Region`.

The measurements and thresholds can simply be numbers. This also avoids assuming that an arbitrary generic `Quantity` type supports numerical comparison.

##### TimeWindowing — Probably remove

The relevant requirement is that visitors should only see sightings from the last 24 hours.

If `EventRecording` already associates a timestamp with each record, this functionality could be provided by a query such as:

```text
EventRecording._recordedBetween(now - 24h, now)
```

Introducing a separate concept might require maintaining a second collection of records and synchronizing their insertion and expiration.

`TimeWindowing` becomes more compelling if there is an independently useful lifecycle associated with window membership, such as configurable windows, expiration events or continuous stream processing.

For the current requirements, I don't see enough justification for that additional complexity.

##### Sharing — Probably remove

This is the most interesting borderline case.

`Sharing` could certainly be a valid independent concept. Imagine an application where users can grant access to items, revoke access, choose audiences and configure sharing durations.

However, in this particular application, visitors cannot choose audiences or independently grant and revoke access to sightings.

Instead, visibility follows a fixed application policy determined by recency and regional occupancy.

The MIT materials explicitly identify access control as one of the responsibilities that can be handled through reactions, also called synchronizations. [6.1040 Software Design](https://61040.github.io/fa26/background/decomposing-into-concepts/)

I would therefore initially express this policy through synchronizations.

An explicit `Sharing` concept would become more attractive if, for example, management could independently conceal particular sightings, restrict sensitive species to rangers or selectively share information with different groups.

##### MapAnnotating — Remove

This is the concept I am least convinced by in proposal B.

There is an important distinction between:

- Letting users create, edit, organize and remove geographical annotations.
- Displaying information that already has a geographical position.

The former could be an excellent concept. The latter is primarily a visualization of existing application state.

In the proposed application, the map displays sightings, vehicles and regions whose existence and positions are already determined elsewhere.

An additional `MapAnnotating` concept risks introducing redundant state and synchronization obligations.

Concept specifications should focus on behavior independently of its particular user-interface realization. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

#### 5. My recommended proposal C

I would start with the following four concepts.

| Concept | Purpose |
| --- | --- |
| **EventRecording[Reporter, Subject, Location]** | Preserve reports of occurrences so that people can subsequently consult their history. |
| **PositionTracking[Entity, Position]** | Allow observers to determine an entity's latest known position. |
| **Geofencing[Item]** | Determine which items lie within defined geographical regions and recognize changes in membership. |
| **Thresholding[Key]** | Determine whether monitored quantities have reached configured limits and report status changes. |

The application would instantiate them approximately as follows.

| Concept | Application instantiation |
| --- | --- |
| EventRecording | `EventRecording[Vehicle, AnimalType, GPSPosition]` |
| PositionTracking | `PositionTracking[Vehicle, GPSPosition]` |
| Geofencing | `Geofencing[Vehicle]` |
| Thresholding | `Thresholding[Region]` |

I have assumed that vehicles identify visitor reporters. If rangers can also submit sightings under their own identities, I would use a more general `Reporter` type.

#### 6. How would these concepts be composed?

The real test of proposal C is whether the required functionality can be expressed through simple synchronizations.

##### Synchronization 1 — Recording a sighting

```text
when
    Request.reportSighting(reporter, animal, position, time)
then
    EventRecording.record(reporter, animal, position, time)
```

Every sighting is recorded, irrespective of regional occupancy.

##### Synchronization 2 — Updating vehicle positions

```text
when
    PositionTracking.update(vehicle, position)
then
    Geofencing.updatePosition(vehicle, position)
```

The two concepts remain independent. Geofencing has no knowledge of the existence of PositionTracking.

##### Synchronization 3 — Monitoring regional occupancy

```text
when
    Geofencing.membershipChanged(region)
where
    Geofencing._itemsInside(region) returns vehicles
then
    Thresholding.measure(region, count(vehicles))
```

The count concerns distinct vehicles. Region creation, boundary changes and vehicle departures must also trigger the appropriate recalculation.

##### Synchronization 4 — Providing sightings to visitors

This is the most important application-specific policy.

A sighting is available to visitors precisely when:

```math
\begin{aligned}
\operatorname{visible}(s,t) \iff {}&
0 \leq t-\operatorname{time}(s)<24\text{h}\\
&\land \neg\exists r \;(
\operatorname{contains}(r,\operatorname{position}(s))\\
&\qquad\qquad\land\operatorname{limitReached}(r))
\end{aligned}
```

In other words, the application provides recent sightings that are outside every currently overloaded region.

This condition belongs to the composition of the concepts. It should be enforced when providing data to visitors and reevaluated when occupancy changes or sightings expire.

It also naturally handles overlapping regions, assuming that one overloaded region is sufficient to suppress a sighting.

##### Synchronization 5 — Providing information to management

The control centre can obtain information directly from the relevant concepts.

| Information | Source |
| --- | --- |
| Current vehicle positions | PositionTracking |
| Animal sightings | EventRecording |
| Historical sightings | EventRecording |
| Defined geographical regions | Geofencing |
| Number of vehicles per region | Geofencing |
| Regional limits and overload status | Thresholding |

The visitor visibility restriction does not apply to management.

The resulting composition can be summarized as follows. The arrows represent synchronizations or information supplied to views.

```mermaid
flowchart TD
    GPS["Vehicle GPS updates"] --> PT["PositionTracking"]
    PT --> GF["Geofencing"]
    GF --> TH["Thresholding"]

    S["Reported sightings"] --> ER["EventRecording"]

    ER --> VP{"Visitor visibility policy"}
    GF --> VP
    TH --> VP
    VP --> VM["Visitor map"]

    ER --> CC["Control centre"]
    PT --> CC
    GF --> CC
    TH --> CC

    ER --> HD["Historical analysis"]
```

#### 7. Would I discard Beaconing entirely?

No. In fact, I think there is a strong alternative design consisting of:

- `Beaconing[Subject]`
- `Logging[Event]`
- `PositionTracking[Entity, Position]`
- `Geofencing[Item]`
- `Thresholding[Key]`

This is essentially proposal A enriched with Geofencing.

I would favor this alternative if temporary geographical announcements were a central abstraction of the application in their own right. For example, if the park also intended to support temporary road hazards, maintenance warnings, temporary attractions or other geographically situated announcements.

For the stated requirements, however, I lean towards proposal C because a visitor's sighting is fundamentally a historical observation whose public visibility is governed by application-specific conditions.

#### Conclusion

My ranking would be:

1. **Proposal C — a simplified B.** Best balance between independence, completeness and simplicity for the stated requirements.
2. **Proposal A extended with Geofencing.** Particularly attractive if temporary geographical announcements are expected to evolve independently.
3. **Proposal B as written.** Good separation of concerns, with some risk of fragmentation.
4. **Proposal A as written.** Elegant and economical, with an important geographical responsibility left unspecified.

The central design insight is that **recording a sighting, determining its geographical context, and deciding whether visitors may currently see it are three distinct concerns.** The first two justify independent concepts. The third, under the current requirements, can be expressed elegantly through their composition.
