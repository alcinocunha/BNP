# One-shot catalogue · Astra · Run 3

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23a00a-8f04-8327-bb47-319e3bb21d5f) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest a catalogue of reusable concepts that can be used to implement the desired functionalities, identifying their name, parameters, purpose, operational principle, and uses of that concept in other apps. Tell me what concrete types you would use in the app, and which instantiations of the concepts would you use.

## Assistant

I would propose **six reusable concepts, instantiated nine times**, for the selected functionality of the Bainomugisha Nature Park (BNP) app.

The central design decision is to **separate recording a sighting from sharing it**. This allows the park to retain complete longitudinal data while independently controlling which sightings visitors can see.

I have prepared a four-page catalogue, including the operational principles, concrete instantiations, references and a worked example.

Both copies are available in this workspace, although I couldn't confirm their permanent save.

#### 1. Design approach

Following Daniel Jackson's *The Essence of Software* and the two MIT guides you provided, I have identified concepts as independent activities with a specific purpose and a characteristic course of action. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Consequently:

- `Vehicle`, `Sighting`, `AnimalKind` and `Region` are **types**.
- `Tracking`, `Mapping` and `TimedSharing` are **concepts**.
- The control centre is a **composition of concepts**.
- Preventing overcrowding by withholding sightings is an **application-specific composition rule**.

The last distinction is particularly important. Jackson's approach allows the individual concepts to remain independent while reactions coordinate their behaviour. [6.1040 Software Design](https://61040.github.io/fa26/background/decomposing-into-concepts/)

#### 2. Catalogue of reusable concepts

The names below are my proposed generalisations of existing behaviours. Parameters between square brackets represent external types, following MIT's concept specification notation. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

##### 2.1 ObservationLogging [Observer, Kind]

**Purpose:** Preserve evidence of observations so that people can subsequently reconstruct and compare what was observed, where and when.

**Operational principle:** An observer records an observation of a particular kind, at a particular location and time. Subsequent observations create additional entries. A reviewer can later retrieve observations by kind, location and time period.

**Uses in other applications**

- **iNaturalist** records observations of organisms with their identification, location and time.
- **eBird** allows historical exploration of bird observations by species, location and period. [help.inaturalist.org +1](https://help.inaturalist.org/en/support/solutions/articles/151000197239-inaturalist-app-the-edit-observation-screen)

**BNP instantiation**

`ObservationLogging[Reporter, AnimalKind]`

This concept creates individuals of type `Sighting`. It supports both submitting spottings and collecting longitudinal data.

##### 2.2 TimedSharing [Item, Audience]

**Purpose:** Allow temporary access to information while avoiding the need to manually withdraw access when its period of relevance ends.

**Operational principle:** A publisher shares an item with an audience until a specified deadline. Members of that audience can access the item until the deadline expires or access is withdrawn earlier. The original item remains available to its owner.

**Uses in other applications**

- **Google Drive** supports expiration dates for access permissions on eligible accounts.
- **Dropbox** supports expiration dates for shared links. [Google Drive Help +1](https://support.google.com/drive/answer/7166529)

**BNP instantiation**

`TimedSharing[Sighting, ViewerGroup]`

The audience is the group of visitors. The deadline is 24 hours after the observation. Access can be withdrawn earlier when a region reaches its capacity.

##### 2.3 Mapping [Item]

**Purpose:** Help people discover geographically distributed items and understand their spatial relationships.

**Operational principle:** An item is associated with a geographical point or area. Users explore the map and select geographical features to identify the corresponding items. When an item's geographical representation changes or is removed, users see the updated map.

**Uses in other applications**

- **Google My Maps** allows users to place markers and draw geographical shapes on layers.
- **eBird** displays the geographical distribution of reported observations. [My Maps Help +2](https://support.google.com/mymaps/answer/3024925?co=GENIE.Platform%3DDesktop&hl=en-CA)

**BNP instantiations**

I would instantiate this concept four times.

| Instance | Instantiation |
| --- | --- |
| VisitorSightings | `Mapping[Sighting]` |
| StaffSightings | `Mapping[Sighting]` |
| StaffVehicles | `Mapping[Vehicle]` |
| StaffRegions | `Mapping[Region]` |

The last three instances are displayed together on the control centre's map.

Notice that the first two instances have identical type parameters but different contents and lifecycles.

##### 2.4 Tracking [Subject]

**Purpose:** Allow someone to determine the latest known position of a moving subject without confusing previous positions with its current position.

**Operational principle:** A subject starts reporting timestamped positions. Each newer position replaces the previous one. An operator can consult the latest known position and when it was obtained. When tracking ends, the subject disappears from the active set.

**Uses in other applications**

- **MyGeotab** tracks the positions of vehicles belonging to a fleet.
- **Google Maps** allows users to follow another person's shared location. [Geotab Support Center +1](https://support.geotab.com/help/mygeotab/fleet-activity/map/the-map)

**BNP instantiation**

`Tracking[Vehicle]`

Each vehicle has one current position, independently of how many mobile phones are associated with it.

Tracking and observation logging have different purposes. When a vehicle moves away from a lion it has spotted, the vehicle's position changes while the location of the original observation remains fixed.

##### 2.5 Geofencing [Site]

**Purpose:** Allow people to define geographical areas within which particular rules or conditions apply.

**Operational principle:** An operator draws a geographical boundary within a site, creating a zone. Given a geographical point, the operator can determine which zones contain it. Changing a boundary changes the geographical membership of points.

**Uses in other applications**

- **Wialon** uses geographical areas to determine whether tracked units are inside or outside them.
- **GpsGate** allows operators to define and modify polygonal geographical boundaries. [Help center +1](https://help.wialon.com/en/wialon-hosting/user-guide/monitoring-system/geofences)

**BNP instantiation**

`Geofencing[Park]`

This concept creates individuals of type `Region`.

It can answer two different questions using the same geographical boundaries.

- Which regions contain a particular vehicle?
- Which regions contain a particular sighting?

##### 2.6 CapacityMonitoring [Space, Occupant]

**Purpose:** Allow operators to detect when the occupancy of a space reaches or exceeds its intended capacity, avoiding duplicate counting of occupants.

**Operational principle:** An operator establishes a maximum occupancy for a space. As distinct occupants enter and leave, its occupancy changes. When the number of occupants reaches the maximum, the space becomes full. When sufficient occupants leave, capacity becomes available again.

**Uses in other applications**

- **HeadCounter** compares the current occupancy of a venue with its maximum capacity.
- **Cvent OnArrival** determines when an event session has reached its attendance capacity. [headcounter.app +1](https://headcounter.app/)

**BNP instantiation**

`CapacityMonitoring[Region, Vehicle]`

Park management establishes the maximum number of visiting vehicles for each region. The control centre can consult its current occupancy and determine whether it is full.

#### 3. Concrete types

I would introduce the following application-specific types.

| Type | Meaning | Origin |
| --- | --- | --- |
| `Vehicle` | A uniquely identified vehicle | Existing park registration |
| `Guide` | A guide who can report observations | Existing staff registration |
| `Reporter` | A vehicle or guide submitting a sighting | Union of the preceding types |
| `AnimalKind` | A recognised kind of animal | Extensible animal catalogue |
| `Sighting` | An individual recorded observation | Created by ObservationLogging |
| `Park` | A geographical site, currently BNP | Application configuration |
| `Region` | An individually identifiable geographical region | Created by Geofencing |
| `ViewerGroup` | An audience with access to shared information | Application configuration |

I would also use the following value types.

| Value type | Meaning |
| --- | --- |
| `GeoPoint` | Latitude and longitude |
| `Polygon` | Geographical boundary |
| `Instant` | A particular moment in time |
| `Duration` | An elapsed period |
| `Natural` | A nonnegative integer for capacities and counts |

One important decision is that `AnimalKind` should be extensible. Introducing a new animal kind should require adding a catalogue entry without modifying the six concepts.

I would also distinguish `Sighting` from an individual animal. Five sightings of lions might correspond to five different lions or five observations of the same lion.

#### 4. Complete list of concept instantiations

| Instance name | Concept instantiation | Responsibility |
| --- | --- | --- |
| `History` | `ObservationLogging[Reporter, AnimalKind]` | Record and preserve all sightings |
| `VisitorAccess` | `TimedSharing[Sighting, ViewerGroup]` | Control temporary access |
| `VisitorSightings` | `Mapping[Sighting]` | Display eligible sightings to visitors |
| `StaffSightings` | `Mapping[Sighting]` | Display sightings to management |
| `Positions` | `Tracking[Vehicle]` | Maintain current vehicle positions |
| `StaffVehicles` | `Mapping[Vehicle]` | Display vehicle positions |
| `Boundaries` | `Geofencing[Park]` | Define regions and determine containment |
| `Load` | `CapacityMonitoring[Region, Vehicle]` | Monitor regional occupancy |
| `StaffRegions` | `Mapping[Region]` | Display boundaries, occupancy and limits |

#### 5. How the concepts work together

The following diagram illustrates the main relationships between the instances.

```mermaid
flowchart TD
    A["History"] --> B["StaffSightings"]
    A --> C["VisitorAccess"]
    C --> D["VisitorSightings"]

    E["Positions"] --> F["StaffVehicles"]
    E --> G["Load"]
    H["Boundaries"] --> G
    H --> I["StaffRegions"]
    G --> I

    H --> J{"Visitor sharing rule"}
    G --> J
    J --> C

    B --> K["Control centre display"]
    F --> K
    I --> K
    D --> L["Visitor display"]
```

The arrows represent coordination through reactions. The individual concepts remain independent.

##### Sharing spottings

When someone reports an animal:

1. `History` records the observation, including the automatically captured time and GPS coordinates.
2. `StaffSightings` plots the observation.
3. `Boundaries` determines which regions contain the sighting.
4. If the applicable regions are below capacity, `VisitorAccess` shares the sighting until its deadline.
5. `VisitorSightings` plots the shared sighting.

##### Park management and control centre

When a vehicle reports a new position:

1. `Positions` updates its latest known position.
2. `StaffVehicles` updates its marker.
3. `Boundaries` determines its current regional membership.
4. `Load` updates occupancy for the affected regions.
5. `StaffRegions` displays the updated counts.

##### Visitor overload prevention

I would express the essential application-specific sharing policy as follows.

Let:

- $R(s)$ be the set of regions containing sighting $s$.
- $N(r)$ be the current number of distinct visiting vehicles in region $r$.
- $C(r)$ be its configured maximum capacity.
- $T(s)$ be the observation time.

A sighting is visible to visitors exactly when

```math
\begin{aligned}
Visible(s,t) \iff {}&
0 \leq t-T(s)<24h\\
&\land \forall r\in R(s),\ N(r)<C(r)
\end{aligned}
```

This rule should be re-evaluated whenever a sighting is recorded, a vehicle moves, a capacity changes, a region is redefined or a sighting expires.

#### 6. Example scenario

Suppose management defines a region around a waterhole with a maximum capacity of three vehicles.

| Event | Visitor map | Control centre | Archive |
| --- | --- | --- | --- |
| Two vehicles present. A lion is spotted. | Lion | Lion, 2/3 | Lion |
| Third vehicle arrives. | Empty | Lion, 3/3 | Lion |
| A giraffe is spotted. | Empty | Lion and giraffe, 3/3 | Both |
| One vehicle leaves. | Lion and giraffe | Both, 2/3 | Both |
| Both sightings become older than 24 hours. | Empty | Historical records available | Both |

This scenario illustrates why separating observation logging, sharing and capacity monitoring is valuable.

#### 7. Concepts I would deliberately leave out

| Candidate | Reason |
| --- | --- |
| `Animal` | An application type. The current requirements concern observations of animal kinds. |
| `Vehicle` | An application type that participates in several concepts. |
| `ControlCentre` | A composition of existing behaviours and visualisations. |
| `Archiving` | Permanent retention already follows from the purpose of ObservationLogging. |
| `OverloadPrevention` | The park-specific policy obtained by coordinating capacity monitoring and sharing. |
| `GPSController` | A technical mechanism supplying geographical coordinates. |
| `Notifying` | Explicitly excluded from the requested scope. |

#### 8. Open design decisions

The requirements leave a few behaviours unspecified. I have adopted the following provisional decisions.

- **Reopening a region.** Restore access to all sightings that are still within their original 24-hour period, including those recorded while the region was full.
- **Overlapping regions.** Withhold a sighting whenever any region containing it is full.
- **Boundary points.** Treat a vehicle or sighting located exactly on a boundary as inside the region.
- **Stale positions.** Indicate uncertainty when vehicle positions become outdated. The acceptable GPS freshness threshold remains to be determined.

Finally, there is an important limitation in the original requirements. Withholding sightings discourages additional vehicles from travelling to overcrowded regions, but it cannot guarantee that the maximum capacity will be respected. A strict guarantee would require an additional concept such as `AdmissionControl[Space, Occupant]`, supported by some means of controlling entry.

For the current scope, I would retain the **six-concept design**. It provides a relatively small, reusable vocabulary while isolating the distinctive behaviour of the nature park in its composition rules.

---

**Files shown in the chat** · `Nature-Park-Concept-Catalogue.docx` · `Nature-Park-Concept-Catalogue.pdf`

The archive includes the conversation text only. The downloadable files are not included.
