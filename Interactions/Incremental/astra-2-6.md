# Astra · Run 2 · Step 6 · Geofencing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2ad0b9-cd10-8332-89b7-d08cbb84b243) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a **SmartCollection[Item]** concept whose purpose is to "Allow users to maintain an up-to-date collection of items satisfying specified criteria, preventing collections from becoming outdated or requiring continuous manual maintenance.", a <strong>LocationLogging[Subject]</strong>concept whose purpose is to "Allow users to keep a historical record of where and when subjects were observed, preventing information about previous observations from being lost as new observations are made.",  a <strong>OccupancyMonitoring[Occupant]</strong>concept whose purpose is to "Allow users to monitor the current occupancy of designated geographical areas against specified capacity limits, preventing overcrowding from going unnoticed.",  a **LiveLocationTracking[Subject]** whose purpose is to "Allow users to continuously follow the current geographical location of subjects, preventing decisions from being based on outdated location information or requiring repeated manual location updates.", and a **SelectiveSharing[Item, Audience]** concept whose purpose is to "Allow users to selectively make items available to particular audiences and subsequently withdraw that availability, preventing unintended disclosure of information or the need to delete items to restrict access.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would retain your five concepts and introduce one additional concept, **`Geofencing[Item]`**, to handle the definition of geographical regions and the determination of which items are located within them.

Having reviewed the [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7), I think this is the most useful addition because geographical membership is relevant to both occupancy monitoring and the selective sharing of animal sightings.

#### 1. Assessment of your existing concepts

Your five concepts already cover most of the required behavior.

| Concept | Application to the nature park |
| --- | --- |
| `SmartCollection[Sighting]` | Automatically maintain a collection of sightings made within the last 24 hours. |
| `LocationLogging[AnimalType]` | Record the geographical location and time of every animal observation, preserving the longitudinal data required by park management. |
| `OccupancyMonitoring[Vehicle]` | Monitor the number of distinct vehicles in each designated region against its maximum capacity. |
| `LiveLocationTracking[Vehicle]` | Continuously update the positions of vehicles displayed in the control centre. |
| `SelectiveSharing[Sighting, Audience]` | Control the availability of sightings to visitors and park management independently. |

However, there is a reusable behavior that remains implicit in your design. Park management must be able to define arbitrary geographical regions and determine which vehicles and sightings belong to each region.

Although this behavior could be incorporated into `OccupancyMonitoring`, it has an independent purpose and applications beyond occupancy monitoring.

This makes it a good candidate for extraction into a separate concept, following Jackson's principle that concepts should represent independently understandable, purposeful behaviors that can be composed with other concepts. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

#### 2. Proposed additional concept

##### Concept — `Geofencing[Item]`

**Parameters**

- `Item` — Any entity or observation that can be associated with a geographical location.

Geographical regions are created and maintained internally by the concept.

**Purpose**

Allow users to define geographical boundaries and automatically determine which items are located within them, preventing the need for repeated manual verification of geographical membership as item locations or boundaries change.

**Operational principle**

A user defines a geographical region by drawing its boundary on a map. When an item is associated with a location inside that boundary, it becomes a member of the region. If its location subsequently changes to a position outside the boundary, it ceases to be a member. When the user modifies the boundary, membership is automatically updated to reflect the new geographical area.

An item may belong to multiple overlapping regions simultaneously.

##### Uses in other applications

| Application | Use of the concept |
| --- | --- |
| **MyGeotab** | Fleet managers define geographical zones and establish rules based on vehicles entering or leaving those zones. [Geotab Support Center +1](https://support.geotab.com/help/mygeotab/fleet-activity/zones/zones) |
| **Home Assistant** | Users define geographical zones such as home, school and work, enabling automatic detection of people's presence within them. [Home Assistant](https://www.home-assistant.io/integrations/zone) |
| **iNaturalist** | Users define geographical boundaries called Places, which determine which wildlife observations fall within particular areas. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000175028) |

The iNaturalist example is particularly relevant because it demonstrates the applicability of this concept to stationary observations as well as moving subjects.

#### 3. Application to the nature park

The concept could be instantiated as `Geofencing[Vehicle | Sighting]`, allowing both kinds of items to share the same geographical boundaries.

It would support two distinct uses.

- **Vehicle membership** — Determine which vehicles are currently inside each region, based on their continuously updated positions.
- **Sighting membership** — Determine which sightings occurred inside each region, based on their recorded observation coordinates.

Consider the following illustrative scenario.

1. Park management draws a region called *Lion Valley* and establishes a capacity of 20 vehicles.
2. There are currently 19 vehicles inside the region.
3. A visitor records a lion sighting inside Lion Valley. The sighting is archived and becomes available to visitors.
4. Another vehicle enters Lion Valley, bringing its occupancy to 20.
5. All sightings within Lion Valley become unavailable to visitors, while remaining accessible to park management.
6. Additional sightings recorded within Lion Valley are archived without being shared with visitors.
7. When a vehicle leaves, the remaining occupancy falls to 19, and sightings that are still within the 24-hour window become available again.

The final step is a design assumption. The requirements specify when sharing must stop but leave the conditions for resuming sharing unspecified.

#### 4. Why this deserves a separate concept

An important consideration in Jackson's theory is whether each concept makes an independent behavioral promise.

The following distinction helps establish the boundaries between your concepts.

| Concept | Question it answers |
| --- | --- |
| `LocationLogging` | Where and when was something observed? |
| `LiveLocationTracking` | Where is something now? |
| **`Geofencing`** | Which geographical regions contain this item? |
| `OccupancyMonitoring` | How many occupants are present, and has the capacity been reached? |
| `SmartCollection` | Which items currently satisfy the specified criteria? |
| `SelectiveSharing` | Who can currently access this item? |

In particular, I would separate the responsibilities of `Geofencing` and `OccupancyMonitoring`. Geographical membership has value even when there are no capacity limits, and occupancy can be monitored in settings where geographical coordinates are irrelevant, such as virtual meeting rooms.

Similarly, `SmartCollection` can use geographical membership as a selection criterion without having to understand how geographical boundaries are defined.

#### 5. Composition of the six concepts

I would implement visitor overload prevention through **synchronizations between concepts**, following Jackson's approach to composing independent behaviors. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

```mermaid
flowchart TD
    A["LiveLocationTracking<br/>Vehicle"] -->|"Position updates"| C["Geofencing<br/>Vehicle or Sighting"]
    B["LocationLogging<br/>AnimalType"] -->|"Observation coordinates"| C
    B -->|"Recorded sightings"| D["SmartCollection<br/>Sighting"]
    C -->|"Vehicle membership"| E["OccupancyMonitoring<br/>Vehicle"]
    C -->|"Sighting membership"| F["SelectiveSharing<br/>Sighting, Audience"]
    E -->|"Capacity status"| F
    D -->|"Sightings from last 24 hours"| F
    F --> G["Visitor map"]
    B --> H["Control centre"]
    A --> H
    E --> H
```

The arrows represent coordination between concepts at the application level. Each concept remains independently understandable.

The resulting visitor sharing policy can be expressed quite simply. A sighting is available to visitors if both conditions hold.

- It was recorded within the last 24 hours.
- Every monitored region containing the sighting is below its capacity limit.

The second condition also handles overlapping geographical regions conservatively.

All sightings remain in the historical record regardless of their availability to visitors.

**My recommendation is therefore to adopt these six concepts.** I would treat the maps as visual representations of their combined state and visitor overload prevention as a composition of their behaviors. The latter discourages further vehicle arrivals by withholding sightings, which is the mechanism specified in the requirements, although it cannot guarantee a hard limit on physical vehicle entry.
