# One-shot catalogue · Astra · Run 2

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23a000-2ee0-8326-904e-4e66f0133de7) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest a catalogue of reusable concepts that can be used to implement the desired functionalities, identifying their name, parameters, purpose, operational principle, and uses of that concept in other apps. Tell me what concrete types you would use in the app, and which instantiations of the concepts would you use.

## Assistant

I would propose **six reusable concepts, with seven concept instances**, for the three functionalities described in the [Bainomugisha Nature Park case study](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7).

The most important design decision is to **separate recording a sighting from making it visible**. This allows the park to retain complete longitudinal records while dynamically controlling what visitors see.

I've also prepared an editable catalogue containing the proposal, references and a worked scenario.

#### 1. Design approach

Following Daniel Jackson's *The Essence of Software* and the MIT material you provided, I have applied four criteria.

- Each concept represents an independently understandable behaviour with a specific purpose.
- Each operational principle describes an archetypal scenario demonstrating how that purpose is achieved.
- Concepts are generalised through type parameters so they can be reused in other applications.
- Application-specific behaviour emerges through the coordination of concept instances, which Jackson calls *synchronizations* and the current MIT course material calls *reactions*. [6.1040 Software Design +2](https://61040.github.io/fa26/background/what-a-concept-is/)

Consequently, `Animal`, `Vehicle`, `Region` and `Sighting` are types. The control centre is a composition of behaviours. Neither requires its own dedicated concept.

#### 2. Catalogue of reusable concepts

The following are proposed concept outlines. The names are my suggested generalisations. The examples identify applications exhibiting comparable behaviour.

##### 2.1 ObservationLogging [Observer, Kind]

**Purpose**<br>Preserve evidence of events in the physical world so they can subsequently be studied.

**Parameters**

- `Observer` — the entity reporting an observation.
- `Kind` — the kind of phenomenon observed.

**Operational principle**<br>An observer records what they observed, where and when. A new observation is created and retained. Subsequently, someone can retrieve the observations of a particular kind, location or period to study what happened.

**Uses in other applications**

- iNaturalist records observations of organisms with their location and time.
- eBird allows historical observations to be explored by species, location and period. [help.inaturalist.org +1](https://help.inaturalist.org/en/support/solutions/articles/151000192921)

**BNP application** — Recording animal sightings and maintaining the longitudinal archive.

##### 2.2 TimeWindowing [Item]

**Purpose**<br>Keep information relevant by automatically excluding items that have become too old.

**Parameter**

- `Item` — the kind of item whose recency matters.

**Operational principle**<br>A time window of a given duration is established. An item associated with a timestamp belongs to the window while its age is below that duration. As time passes, the item automatically leaves the window, even if no new items arrive.

**Uses in other applications**

- USGS Latest Earthquakes displays earthquakes from the preceding 24 hours.
- Grafana dashboards support rolling time ranges, such as the last 24 hours. [U.S. Geological Survey +1](https://www.usgs.gov/earthquake-hazards)

**BNP application** — Determining which sightings are recent enough to be shared with visitors.

##### 2.3 Tracking [Subject]

**Purpose**<br>Allow someone to determine the current whereabouts of a moving subject.

**Parameter**

- `Subject` — the kind of entity being tracked.

**Operational principle**<br>A subject begins being tracked. Successive position reports update its latest known position and measurement time. An interested party can consult that position until tracking ends.

**Uses in other applications**

- MyGeotab provides current locations of vehicles and other fleet assets. [Geotab Support Center](https://support.geotab.com/help/mygeotab/fleet-activity/map/the-map)

**BNP application** — Maintaining the current position of every vehicle in the park.

There is an important distinction between `Tracking` and `ObservationLogging`. Tracking is concerned with the latest known position, whereas observation logging preserves individual historical events.

##### 2.4 Zoning [Site]

**Purpose**<br>Allow users to define geographical areas of interest and consistently determine which locations belong to them.

**Parameter**

- `Site` — the geographical territory in which zones are defined.

**Operational principle**<br>A user draws and names a geographical boundary within a site, creating a zone. Subsequently, the user can determine which zones contain a given geographical point. Changing a boundary changes the outcome of subsequent containment checks.

**Uses in other applications**

- MyGeotab allows fleet administrators to draw geographical zones, edit their boundaries and analyse visits to them. [Geotab Support Center](https://support.geotab.com/help/mygeotab/fleet-activity/zones/zones)

**BNP application** — Allowing park management to define arbitrary regions and determine which regions contain a vehicle or a sighting.

##### 2.5 CapacityMonitoring [Area, Unit]

**Purpose**<br>Enable managers to recognise when the occupancy of an area reaches an acceptable maximum.

**Parameters**

- `Area` — the kind of area whose capacity is monitored.
- `Unit` — the kind of entity occupying capacity.

**Operational principle**<br>A manager establishes a maximum occupancy for an area. As distinct units enter and leave, occupancy increases and decreases. The area becomes full when occupancy reaches its maximum and ceases to be full when occupancy drops below it.

**Uses in other applications**

- ABC Fitness DataTrak allows fitness clubs to configure maximum occupancy and monitor checked-in members against that capacity. [help.abcfitness.com](https://help.abcfitness.com/help/datatrak_help/Check_In/Manage-Occupancy.htm)

**BNP application** — Maintaining the current vehicle count and maximum permitted occupancy of each region.

Importantly, this concept can operate without geographical coordinates. The same concept could monitor occupancy in a conference room using check-ins and check-outs.

##### 2.6 MapPublishing [Item]

**Purpose**<br>Allow an audience to understand the geographical distribution and spatial relationships of items of interest.

**Parameter**

- `Item` — the kind of item represented on the map.

**Operational principle**<br>A publisher places an item on a shared map at a specified geographical location or shape. Viewers can inspect its position and associated information. When the publisher moves, updates or withdraws the item, the shared map reflects that change.

**Uses in other applications**

- Google My Maps allows users to place markers, edit geographical information and share maps with others. [My Maps Help +1](https://support.google.com/mymaps/answer/3024925?hl=en)

**BNP application** — Publishing both the visitor map and the control-centre map, using two independent instances.

#### 3. Concrete types for the nature park application

In Jackson's approach, the external types of a concept can be represented as parameters in square brackets. Concepts can also introduce new types themselves. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

I would use the following application-specific types.

| Type | Meaning | Origin |
| --- | --- | --- |
| `Park` | A nature park, currently BNP | Application |
| `Vehicle` | A distinct vehicle visiting the park | External registration system |
| `Guide` | A park guide who can report observations | External account system |
| `Reporter` | Either a `Vehicle` or a `Guide` | Union type |
| `AnimalType` | A kind of animal, such as lion, impala or butterfly | Extensible catalogue |
| `Sighting` | An identifiable observation of an animal | Created by `ObservationLogging` |
| `Region` | An identifiable geographical area | Created by `Zoning` |
| `ControlItem` | A `Sighting`, `Vehicle` or `Region` | Union type |

I would also use these predefined value types.

| Value type | Meaning |
| --- | --- |
| `Point` | GPS latitude and longitude |
| `Polygon` | Geographical boundary |
| `Instant` | A point in time |
| `Duration` | An elapsed period of time |
| `Nat` | A non-negative integer, used for counts and limits |
| `String` | Names and descriptive information |

Two design decisions are particularly relevant here.

- **Visitor identity.** Following your assumption, a visitor corresponds to a vehicle. Multiple phones associated with the same vehicle must contribute only once to regional occupancy.
- **Animal extensibility.** `AnimalType` should be an extensible catalogue of identifiable animal types. Supporting a new animal should require adding a catalogue entry without modifying the concepts.

I have assumed that guides can also submit sightings independently.

#### 4. Concept instantiations

Using a notation in which the left-hand side names the instance and the right-hand side identifies the generic concept with its concrete type arguments, I propose the following.

| Instance | Instantiation | Responsibility |
| --- | --- | --- |
| `Log` | `ObservationLogging[Reporter, AnimalType]` | Record and retain all sightings |
| `Recent` | `TimeWindowing[Sighting]` | Maintain the sightings from the last 24 hours |
| `Cars` | `Tracking[Vehicle]` | Maintain current vehicle positions |
| `Areas` | `Zoning[Park]` | Define regions and determine geographical containment |
| `Occupancy` | `CapacityMonitoring[Region, Vehicle]` | Monitor vehicle counts and regional limits |
| `VisitorMap` | `MapPublishing[Sighting]` | Display sightings eligible for sharing |
| `ControlMap` | `MapPublishing[ControlItem]` | Display sightings, vehicles, regions and occupancy information |

The duration of 24 hours is a configuration value of `Recent`. Similarly, maximum occupancy is established separately for each region in `Occupancy`.

##### Relationships between the instances

```mermaid
flowchart TD
    L["Log"]
    T["Recent"]
    C["Cars"]
    Z["Areas"]
    O["Occupancy"]
    V["VisitorMap"]
    M["ControlMap"]

    L -->|Dated sightings| T
    L -->|All sightings| M
    C -->|Vehicle positions| M
    C -->|Current positions| O
    Z -->|Region membership| O
    Z -->|Boundaries| M
    O -->|Counts and limits| M
    T -->|Recent sightings| V
    O -->|Capacity status| V
    Z -->|Sighting locations in regions| V
```

The arrows represent information coordinated through synchronizations. The concepts remain independent and have no direct knowledge of one another.

#### 5. How the concepts fulfil the requirements

Although you are currently focusing on concept identification, sketching the principal synchronizations is useful for checking that the decomposition is sufficient.

| Requirement | Participating instances |
| --- | --- |
| Register an animal sighting with GPS and time | `Log` |
| Share sightings on a map | `Log`, `VisitorMap` |
| Show only sightings from the last 24 hours | `Recent`, `VisitorMap` |
| Display every vehicle's position | `Cars`, `ControlMap` |
| Maintain longitudinal observation data | `Log` |
| Define arbitrary geographical regions | `Areas`, `ControlMap` |
| Establish maximum occupancy | `Occupancy` |
| Display real-time regional occupancy | `Cars`, `Areas`, `Occupancy`, `ControlMap` |
| Suppress sightings in full regions | `Areas`, `Occupancy`, `Recent`, `VisitorMap` |
| Retain suppressed sightings | `Log`, `ControlMap` |

##### The central synchronization

The most interesting application-specific behaviour concerns visitor overload prevention.

A sighting should be published on the visitor map exactly when:

1. It belongs to the current 24-hour window.
2. Every managed region containing its recorded location is below its capacity.

Expressed more formally, letting $R(s)$ denote the regions containing sighting $s$:

```math
\begin{aligned}
Visible(s) \iff {} & Recent(s)\\
& {}\land \forall r \in R(s),\\
& \quad Occupancy(r)<Capacity(r)
\end{aligned}
```

This rule should be re-evaluated whenever a sighting is recorded, a vehicle moves, a region changes, a capacity changes or a sighting expires.

##### Example scenario

Suppose park management defines a region called *River Bend* with a maximum capacity of three vehicles.

| Event | Vehicle count | Visitor map | Control centre and archive |
| --- | --- | --- | --- |
| A lion is spotted | 2/3 | Lion visible | Lion recorded |
| A third vehicle enters | 3/3 | Lion withdrawn | Lion retained |
| An impala is spotted | 3/3 | Neither visible | Both recorded |
| One vehicle leaves | 2/3 | Both visible | Both retained |
| The lion sighting reaches 24 hours | 2/3 | Only impala visible | Both retained |

The requirements leave some details open. I have assumed that existing sightings are withdrawn when a region becomes full, that still-recent sightings become visible again when capacity becomes available, and that overlapping regions use the most restrictive applicable limit. I would also treat points on a region boundary as being inside it.

#### 6. Why I would avoid additional concepts

One of the most useful aspects of concept design is deciding which apparent functionalities do not warrant independent concepts.

| Candidate concept | Reason for excluding it |
| --- | --- |
| `AnimalSpotting` | Already captured by the more general `ObservationLogging` concept. |
| `Archiving` | The observation log already fulfils the requirement to retain every sighting. A separate concept would become useful if there were an independent archival lifecycle. |
| `ControlCentre` | Represents a composition of tracking, zoning, occupancy monitoring and map publishing. |
| `VisitorOverloadPrevention` | The distinctive behaviour emerges from coordinating occupancy and publication. |
| `Counting` | Counting distinct occupants is naturally part of the purpose of `CapacityMonitoring`. |
| `GPSController` | A technical mechanism for obtaining position values. |
| `AnimalCatalogue` | An extensible type is sufficient until independent catalogue management behaviour is required. |

The closest precedent for the park's distinctive behaviour is arguably **eBird's treatment of sensitive species**. eBird preserves observation records for scientific purposes while restricting the geographical information available publicly. BNP applies a comparable separation using current vehicle occupancy as its criterion. [support.ebird.org](https://support.ebird.org/en/support/solutions/articles/48000803210)

One final distinction matters for the requirements. The proposed design **discourages overcrowding by withholding information**. It cannot guarantee that vehicles will stay below the regional maximum. Enforcing a hard capacity limit would require an additional concept such as `AdmissionControl[Area, Vehicle]` and a means of controlling entry.

For the requirements as currently written, I would retain the six-concept decomposition. It provides a small, reusable vocabulary while keeping the park's distinctive policy explicit in the synchronizations.

---

**File shown in the chat** · `BNP-Concept-Catalogue.docx`

The archive includes the conversation text only. The downloadable file is not included.
