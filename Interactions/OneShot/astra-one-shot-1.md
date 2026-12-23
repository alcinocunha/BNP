# One-shot catalogue · Astra · Run 1

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b239fbf-80e4-8331-ba16-826d9ec079e8) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest a catalogue of reusable concepts that can be used to implement the desired functionalities, identifying their name, parameters, purpose, operational principle, and uses of that concept in other apps. Tell me what concrete types you would use in the app, and which instantiations of the concepts would you use.

## Assistant

I would propose **six reusable concepts, instantiated nine times**, for the three functionalities described in the [Bainomugisha Nature Park case study](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7).

The central design decision is to **separate recording a sighting from publishing it**. This allows the park to suppress sightings in overcrowded regions while preserving all the information needed for longitudinal wildlife monitoring.

I have also prepared an editable catalogue containing the concept outlines, concrete types, instantiations, references and a worked example.

#### 1. Identifying the concepts

Following Daniel Jackson's approach, I have looked for independent, purposeful behaviours that can be understood and reused outside the nature park application. Each concept has a purpose and an operational principle expressed through a characteristic scenario. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

I would decompose the requirements as follows.

| Functionality | Concepts |
| --- | --- |
| Sharing spottings | `ObservationLogging`, `TimedPublishing`, `Mapping` |
| Park management and control centre | `ObservationLogging`, `Tracking`, `Mapping` |
| Visitor overload prevention | `Zoning`, `OccupancyMonitoring`, `TimedPublishing`, `Mapping` |

The overlap is intentional. A significant benefit of concept design is that the same concept can contribute to several functionalities.

#### 2. Catalogue of reusable concepts

I use square brackets to denote external type parameters, following the MIT course's concept specification notation. [6.1040 Software Design](https://61040.github.io/fa26/background/specifying-concepts/)

##### 2.1. `ObservationLogging [Subject, Place]`

**Purpose**

Preserve evidence of what was observed, where and when, so that observations can be studied and compared over time.

**Operational principle**

An observer records an observation of a subject at a particular place and time. A subsequent observation of the same subject creates another record. An analyst can later retrieve both observations by subject, location or time period.

**Uses in other applications**

- **iNaturalist** records encounters with organisms at particular locations and times.
- **eBird** records bird observations associated with locations and observation periods. [help.inaturalist.org +1](https://help.inaturalist.org/en/support/solutions/articles/151000192921)

**Application to BNP**

Records animal sightings and maintains the complete longitudinal history, independently of whether a sighting is ever shown to visitors.

---

##### 2.2. `TimedPublishing [Item, Audience]`

**Purpose**

Make information available to selected audiences for as long as it remains relevant.

**Operational principle**

A publisher makes an item available to two audiences until a specified deadline. The publisher subsequently withdraws the item from one audience. The other audience continues to have access until the deadline expires.

**Uses in other applications**

- **Signal Stories** allows stories to be shared with selected audiences for 24 hours.
- **Instagram Stories** disappear from public view after 24 hours while remaining accessible through an archive. [Signal Support +1](https://support.signal.org/hc/en-us/articles/5008009166234-Stories)

**Application to BNP**

Controls which sightings visitors and control centre personnel can access. It supports both the 24-hour visibility period and the withdrawal of sightings when a region becomes overcrowded.

The concept itself knows nothing about animals, vehicles or overcrowding.

---

##### 2.3. `Mapping [Item]`

**Purpose**

Help people understand the geographical distribution of items and their spatial relationships.

**Operational principle**

A contributor places an item on a map using a point or an area. A reader explores the map and selects the item to obtain further information. When the contributor updates or removes the item from the map, the reader sees the corresponding change.

**Uses in other applications**

- **ArcGIS Online** organises geographical information into independently managed layers.
- **iNaturalist Explore** presents observations as selectable geographical markers. [doc.esri.com +1](https://doc.esri.com/en/arcgis-online/latest/reference/layers.html)

**Application to BNP**

Provides independent geographical layers for sightings, vehicles and management regions.

This is particularly valuable because the visitor map and the control centre map require different information.

---

##### 2.4. `Tracking [Object]`

**Purpose**

Allow an interested party to determine the current whereabouts of a moving object.

**Operational principle**

An object reports its position and the time at which it was measured. As the object moves, newer position reports supersede previous ones. An interested party can consult the latest known position and its age until tracking ends.

**Uses in other applications**

- **MyGeotab** displays the current locations of fleet vehicles.
- **Google Maps Location Sharing** allows users to follow the recent location of another person. [Geotab Support Center +1](https://support.geotab.com/help/mygeotab/fleet-activity/map/the-map)

**Application to BNP**

Maintains the current position of each vehicle in the park, providing information for the control centre and regional occupancy calculations.

There is an important distinction between `Tracking` and `ObservationLogging`. The former maintains the latest known position of an object. The latter preserves successive observations as historical evidence.

---

##### 2.5. `Zoning`

**Parameters**

None. The concept introduces its own `Zone` type and uses geographical points and polygons as fixed value types.

**Purpose**

Allow people to establish geographical boundaries and consistently determine which locations fall within them.

**Operational principle**

An operator draws and names a region on a map. Given a geographical point, the operator can determine all the regions containing that point. The operator subsequently modifies a boundary, changing which points belong to the region.

**Uses in other applications**

- **MyGeotab** allows fleet managers to draw and reshape geographical zones.
- **Wialon** supports geographical fences, including polygonal regions. [Geotab Support Center +1](https://support.geotab.com/help/mygeotab/fleet-activity/zones/zones)

**Application to BNP**

Allows park management to define arbitrary regions and determine both which vehicles and which sightings lie within them.

Keeping this concept independent allows the same geographical boundaries to be reused for several purposes.

---

##### 2.6. `OccupancyMonitoring [Area, Occupant]`

**Purpose**

Allow operators to recognise excessive occupancy and determine when overcrowding has subsided.

**Operational principle**

An operator establishes a maximum occupancy for an area. Each distinct occupant entering the area increases its occupancy. When the occupancy reaches the maximum, the area becomes full. When departures bring occupancy below the maximum, the area ceases to be full.

**Uses in other applications**

- **FootfallCam** monitors occupancy against configurable maximum thresholds.
- **AXIS Occupancy Estimator** uses arrivals and departures to monitor occupancy levels in real time. [footfallcam.com +1](https://www.footfallcam.com/people-counting/knowledge-base/chapter-17-live-occupancy-configuration/?hilite=%27space%27%2C%27occupancy%27)

**Application to BNP**

Maintains the number of vehicles within each management region and determines whether the region has reached its limit.

The consequences of reaching the limit belong to the application's coordination rules.

#### 3. Concrete types

I would use the following application-specific types.

| Type | Meaning | Origin |
| --- | --- | --- |
| `AnimalKind` | A type of animal, such as a lion, leopard or impala | External catalogue |
| `Vehicle` | A registered vehicle representing one visitor | Existing registration system |
| `Point` | A geographical coordinate consisting of latitude and longitude | Value type |
| `Polygon` | A closed geographical boundary | Value type |
| `Instant` | A particular moment in time | Value type |
| `Sighting` | An individual recorded animal observation | `ObservationLogging.Observation` |
| `Region` | A geographical region defined by park management | `Zoning.Zone` |
| `Audience` | Either `Visitors` or `ControlCentre` | Application-defined enumeration |

I would make `AnimalKind` an extensible catalogue of values. This accommodates the case study's evolution requirement that new animal types can be supported in the future.

I would also ensure that multiple mobile phones associated with the same vehicle identify a single `Vehicle`. Otherwise, a family travelling together could artificially inflate regional occupancy.

#### 4. Concept instantiations

The following are the nine instances I would introduce.

| Instance name | Concept instantiation | Responsibility |
| --- | --- | --- |
| `WildlifeLog` | `ObservationLogging[AnimalKind, Point]` | Maintain the complete history of sightings. |
| `LiveSharing` | `TimedPublishing[Sighting, Audience]` | Determine which audiences can access a sighting and until when. |
| `CarPositions` | `Tracking[Vehicle]` | Maintain current vehicle positions. |
| `ParkZones` | `Zoning` | Define and maintain park regions. |
| `RegionalLoad` | `OccupancyMonitoring[Region, Vehicle]` | Maintain vehicle counts and regional limits. |
| `VisitorPins` | `Mapping[Sighting]` | Display sightings available to visitors. |
| `StaffPins` | `Mapping[Sighting]` | Display sightings available to the control centre. |
| `StaffCars` | `Mapping[Vehicle]` | Display vehicle positions. |
| `StaffRegions` | `Mapping[Region]` | Display regions, occupancy and maximum capacity. |

Notice that `Mapping` is instantiated four times, including twice with exactly the same type argument.

`VisitorPins` and `StaffPins` are independent instances of `Mapping[Sighting]`. They refer to the same underlying sightings but can contain different sets of them.

The 24-hour duration and the maximum occupancy of each region are configuration values supplied to the instances. They are distinct from the concepts' type parameters.

#### 5. How the concepts work together

Although you are currently focusing on identifying concepts, it is useful to outline their coordination to check whether the decomposition is sufficient.

Jackson's approach allows independent concepts to be composed through coordination rules while preserving their individual behaviours. [6.1040 Software Design](https://61040.github.io/fa26/background/decomposing-into-concepts/)

```mermaid
flowchart TD
    A["WildlifeLog"] --> B["LiveSharing"]
    C["CarPositions"] --> D["RegionalLoad"]
    E["ParkZones"] --> D
    E --> F{"Visitor sharing rule"}
    D --> F
    F --> B
    B --> G["VisitorPins"]
    B --> H["StaffPins"]
    C --> I["StaffCars"]
    D --> J["StaffRegions"]
    E --> J
    G --> K["Visitor map"]
    H --> L["Control centre display"]
    I --> L
    J --> L
```

The arrows represent coordination between concept instances. The visitor sharing rule is application-specific behaviour.

##### Sharing a sighting

1. A visitor selects an animal kind.
2. The smartphone supplies the current location and time.
3. `WildlifeLog` records the observation and creates a `Sighting`.
4. `LiveSharing` makes the sighting available to the control centre.
5. If the region is below capacity, `LiveSharing` also makes it available to visitors.
6. The corresponding map layers are updated.

##### Updating vehicle positions

1. `CarPositions` receives a new vehicle position.
2. `ParkZones` determines which regions contain that position.
3. `RegionalLoad` updates occupancy for the affected regions.
4. `StaffCars` and `StaffRegions` are updated.
5. The visitor sharing rule is reevaluated.

##### Preventing visitor overload

For a region $r$, define its occupancy as

```math
\operatorname{occupancy}(r)
=
|\{v\in Vehicle \mid position(v)\in r\}|
```

A region is full whenever

```math
\operatorname{occupancy}(r)\geq\operatorname{limit}(r)
```

A sighting $s$ is visible to visitors when

```math
\begin{aligned}
\operatorname{visible}(s)\iff {}&
0\leq now-time(s)<24h\\
&\land\ \forall r\in regions(location(s)):\\
&\qquad \operatorname{occupancy}(r)<\operatorname{limit}(r)
\end{aligned}
```

This also handles overlapping regions. If a sighting belongs to two regions and either one is full, the sighting is withheld.

##### Example scenario

Suppose park management establishes a region around a waterhole with a maximum occupancy of two vehicles.

| Event | Visitor map | Control centre | Historical archive |
| --- | --- | --- | --- |
| 09:00 — First vehicle reports a leopard | Leopard | Leopard, 1/2 vehicles | Leopard |
| 09:05 — Second vehicle enters | Empty | Leopard, 2/2 vehicles | Leopard |
| 09:08 — A lion is reported | Empty | Leopard and lion, 2/2 vehicles | Leopard and lion |
| 09:20 — One vehicle leaves | Leopard and lion | Leopard and lion, 1/2 vehicles | Leopard and lion |
| Next day, 09:00 | Lion | Lion, 1/2 vehicles | Leopard and lion |

This scenario illustrates why recording, publishing and mapping deserve separate concepts.

#### 6. Concepts I would deliberately leave out

Some apparently natural candidates do not warrant independent concepts at this stage.

| Candidate | Reason |
| --- | --- |
| `Animal`, `Vehicle`, `Sighting`, `Region` | These are domain types. |
| `GPS` | A technological mechanism for obtaining geographical information. |
| `ControlCentre` | A composition of existing concepts presented through a common interface. |
| `Archiving` | The historical preservation requirement is already fulfilled by `ObservationLogging`. |
| `OverloadPrevention` | An application-specific coordination policy involving several independent concepts. |
| `Counting` | Counting is part of the behaviour of `OccupancyMonitoring`. |
| `Notifying`, `Subscribing` | Explicitly excluded from the requested scope. |

In particular, I would resist introducing an `OverloadPrevention` concept at this point. Its distinctive behaviour arises from combining geographical information, occupancy monitoring and selective publication.

#### 7. Design decisions requiring validation

The case study leaves a few behaviours unspecified. I have adopted the following interpretations.

- **Existing sightings disappear** when their region reaches capacity, including sightings published before the limit was reached.
- **Unexpired sightings reappear** when occupancy falls below the limit, retaining their original expiration times.
- **Overlapping regions** are evaluated independently, with any full region sufficient to suppress a sighting.
- **The control centre's live map** uses the same 24-hour window, while staff retain access to the complete historical archive.
- **Boundary points** count as inside a region.

One important limitation is that suppressing sightings discourages additional arrivals but cannot guarantee that the maximum number of vehicles is respected. Enforcing a hard capacity limit would require an additional concept, such as `AdmissionControl[Area, Entrant]`.

My recommendation is to start with the six concepts above. They provide a relatively small, reusable catalogue in which **the park's distinctive functionality emerges primarily from the coordination of familiar concepts**.

---

**File shown in the chat** · `BNP-Concept-Catalogue.docx`

The archive includes the conversation text only. The downloadable file is not included.
