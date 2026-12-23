# Astra · Run 1 · Step 6 · HistoryKeeping

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23b684-9e2c-8333-8d32-d6585c4baf6e) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a OccupancyMonitoring[Zone, Occupant] concept whose purpose is to "Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding.", a concept ObservationSharing[Reporter, Subject, Location] whose purpose is to "Enable people to benefit from observations made by others by sharing what was observed, where and when, preventing potentially useful information from remaining known only to those who witnessed it.", a concept LocationTracking[Entity, Location] whose purpose is to "Enable people to determine the current or most recently known location of moving entities, preventing uncertainty about their whereabouts as they move.", a concept Geofencing[Location] whose purpose is to "Enable people to determine consistently whether locations fall within geographical areas of interest, preventing uncertainty and inconsistent decisions about which areas contain them.", and a SelectivePublishing[Item, Audience] whose purpose is to "Enable publishers to control which audiences can access particular items of information, preventing their inappropriate disclosure while preserving their availability to other audiences.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your five concepts and introduce **`HistoryKeeping[Subject, Event]`** as a sixth concept.

Having reviewed the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think the main gap in your current design concerns the collection of longitudinal data for monitoring animal populations.

#### 1. Are your existing concepts sufficient?

Your five concepts provide good coverage of the requested functionalities.

| Concept | Responsibility in the nature park app |
| --- | --- |
| `ObservationSharing` | Allow visitors to report animal sightings and benefit from sightings reported by others. |
| `LocationTracking` | Maintain the latest known position of each vehicle. |
| `Geofencing` | Allow management to define geographical regions and determine which contain a given vehicle or sighting. |
| `OccupancyMonitoring` | Maintain the number of distinct vehicles in each region and determine whether its configured capacity has been reached. |
| `SelectivePublishing` | Control the availability of sightings to visitors and park management. |
| **`HistoryKeeping`** | **Preserve all sightings over time and enable management to examine historical patterns.** |

The last responsibility deserves particular attention because the requirements establish two different expectations regarding the lifetime of a sighting.

- Visitors should only see sightings from the last 24 hours.
- Park management should retain all sightings for longitudinal analysis, including those withheld from visitors because of overcrowding.

None of your existing purposes explicitly captures the second expectation.

#### 2. Proposed additional concept

##### `HistoryKeeping[Subject, Event]`

**Parameters**

| Parameter | Meaning | Nature park instantiation |
| --- | --- | --- |
| `Subject` | Something whose history is of interest. | `AnimalSpecies` |
| `Event` | An occurrence concerning a subject whose details are worth preserving. | `Sighting` |

**Purpose**

> Enable people to examine what has happened to or concerning a subject over time, preventing the loss of historical information needed to understand past occurrences and identify patterns or changes.

**Operational principle**

> When an event concerning a subject occurs, it is recorded together with the time at which it occurred. As further events concerning that subject occur, they are added to its history, preserving earlier entries. Later, someone can retrieve the events concerning that subject during a chosen period, examine them chronologically and compare them with events from other periods.

This formulation follows Jackson's approach of describing an independent behaviour through its motivation and an archetypal usage scenario, while eliminating details specific to the original application. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

##### Application to the nature park

`HistoryKeeping[AnimalSpecies, Sighting]`

Consider the following scenario.

1. A visitor reports a leopard sighting at 10:00 on Monday.
2. Another visitor reports a leopard sighting at 15:00 in a region that has already reached its vehicle capacity.
3. Both sightings are recorded in the leopard sighting history, although the second is withheld from visitors.
4. After 24 hours, neither sighting appears on the visitor map.
5. Six months later, park management retrieves leopard sightings from that period to investigate changes in their geographical distribution.

The historical record remains available independently of the decisions governing publication.

#### 3. Uses of this concept in other applications

| Application | Concept instantiation | How it is used |
| --- | --- | --- |
| **eBird** | `HistoryKeeping[BirdSpecies, Observation]` | Researchers and birdwatchers examine historical observations and compare reporting frequencies across regions, seasons and years. [support.ebird.org](https://support.ebird.org/en/support/solutions/articles/48001255130-ebird-bar-charts-and-graphs) |
| **Strava** | `HistoryKeeping[Athlete, Activity]` | Athletes retrieve previous training activities and examine their progress over months and years. [Strava Help Center](https://support.strava.com/en-us/articles/15402077-training-log) |
| **Instagram** | `HistoryKeeping[Account, Story]` | Users can revisit archived stories after their normal 24-hour publication period has ended. [Meta for Business](https://business-auth.facebook.com/business/learn/lessons/instagram-stories?locale=en_GB) |

Instagram is particularly interesting because it illustrates the same distinction between temporary publication and historical preservation that appears in your requirements.

#### 4. Why separate this from `ObservationSharing`?

Following Jackson's principle of concept independence, I would ask whether each behaviour remains useful in the absence of the other.

- **ObservationSharing without HistoryKeeping** — A traffic application where drivers share temporary reports of road hazards that are discarded once they become irrelevant.
- **HistoryKeeping without ObservationSharing** — A private training diary where an athlete records activities exclusively for personal analysis.

Both are meaningful applications. This provides a strong argument for treating them as independent concepts with different purposes.

It also allows the park to change its historical retention policy without affecting how visitors share observations, or to change its publication policy without compromising its historical records.

#### 5. How the six concepts work together

I would implement the remaining application-specific behaviour through **synchronizations between concepts**.

| Trigger | Coordinated behaviour |
| --- | --- |
| A sighting is reported | Record it in `HistoryKeeping`, determine its regions through `Geofencing` and establish its visibility through `SelectivePublishing`. |
| A vehicle changes location | Update `LocationTracking`, determine its region memberships through `Geofencing` and update `OccupancyMonitoring`. |
| A region reaches capacity | Use `SelectivePublishing` to withhold sightings in that region from all visitors while preserving management access. |
| A region falls below capacity | Restore visitor access to otherwise eligible sightings. |
| A sighting becomes 24 hours old | Remove its visibility from the visitor map while preserving its historical record. |

I have assumed that visibility is restored when overcrowding subsides, provided the sighting is still less than 24 hours old and no other overlapping region containing it is at capacity. The requirements leave this behaviour open.

I would also treat the control centre's combined map as a presentation of information supplied by these concepts. Its existence alone does not justify another concept.

**My recommendation is therefore to proceed with these six concepts.** `HistoryKeeping` fills a distinct functional gap, has a recognizable operational principle, is independently reusable, and supports a requirement that could otherwise become an implicit and easily overlooked responsibility of `ObservationSharing`.
