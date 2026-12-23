# One-shot catalogue · Sol · Run 1

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b239e5d-4458-8332-b445-44fea03f2277) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest a catalogue of reusable concepts that can be used to implement the desired functionalities, identifying their name, parameters, purpose, operational principle, and uses of that concept in other apps. Tell me what concrete types you would use in the app, and which instantiations of the concepts would you use.

## Assistant

I recommend **seven reusable concepts**, with application-level synchronizations connecting them. The central design choice is to **retain every sighting permanently while controlling its current visibility to visitors**.

This follows the supplied guidance: a concept describes purposeful behavior, and independently defined concepts are coordinated through composition. `Vehicle`, `Sighting`, and `Region` provide the domain types used in that composition. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

The catalogue below is my proposed decomposition of the [BNP requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit). The examples identify recognizable behaviors in other apps; the concept names are proposed names for your design.

**Reusable concept catalogue**

Square brackets denote type parameters. Durations, geographic boundaries, and numerical limits are configuration or state values.

| Concept | Parameters | Purpose | Operational principle | Uses in other apps |
| --- | --- | --- | --- | --- |
| **EventRecording** | `Reporter`, `Subject`, `Location` | Preserve reports of occurrences so people can consult what happened later. | A reporter records an occurrence, specifying its subject, location, and occurrence time. The system assigns an event identity and retains the record for subsequent historical queries. | **iNaturalist** records encounters with organisms at particular times and locations. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000169927-what-is-an-observation-%C2%A0) |
| **PositionTracking** | `Entity`, `Position` | Let observers find an entity’s latest known position. | Tracking begins for an entity; successive timestamped updates replace its current position. An observer can inspect the latest position and its age. Tracking ends when the entity leaves the tracked population. | **Google Maps** location sharing lets recipients see a device’s recent location as it changes. [Google Maps Help](https://support.google.com/maps/answer/15437054?hl=en) |
| **Geofencing** | `Item`, `Region` | Recognize which items lie within designated geographic areas. | An operator defines a region’s boundary and supplies item positions. The concept maintains which items are inside each region; moving an item or editing a boundary updates membership. | **ArcGIS GeoEvent Server** classifies events as inside or outside geofences and recognizes entry and exit. [Documentation for ArcGIS Enterprise](https://enterprise.arcgis.com/en/geoevent/11.3/analyze/spatial-filters.htm) |
| **Thresholding** | `Key` | Recognize when a monitored quantity reaches a configured limit. | An operator sets a limit for a key and supplies its current quantity. The key becomes *at limit* when the quantity reaches or exceeds the limit, and returns below limit when the quantity falls. | **Grafana** lets users configure thresholds that change a metric’s displayed status when a limit is met or exceeded. [Grafana documentation](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-thresholds/) |
| **TimeWindowing** | `Item` | Keep a current collection relevant to a moving period of time. | Timestamped items enter the current collection when their timestamps lie within the configured window. As time advances, older items leave that collection. | **Grafana** supports moving ranges such as “last five minutes,” relative to the current time. [Grafana documentation](https://grafana.com/docs/grafana/latest/visualizations/dashboards/use-dashboards/) |
| **Sharing** | `Item`, `Audience` | Control which audiences can obtain an item over time. | An item is shared with an audience, whose members can then obtain it. Withdrawing that share removes subsequent access for that audience while preserving shares with other audiences. | **Google Drive** supports granting and removing access for people or groups independently of optional notification delivery. [Google Drive Help](https://support.google.com/drive/answer/7166529?co=GENIE.Platform%3Ddesktop&hl=en) |
| **MapAnnotating** | `Feature` | Help people locate and inspect geographically situated information. | A feature is placed on a map using a point or area geometry and an annotation. People navigate the map and select features to inspect them. Updating or removing a feature changes its map representation. | **Google My Maps** supports named markers, editable places, and drawn areas. [My Maps Help +1](https://support.google.com/mymaps/answer/3024925?hl=en) |

These boundaries keep the concepts independent. For example, `Sharing` understands items and audiences; the application supplies the rule that determines when a sighting should be shared. Similarly, `Thresholding` receives quantities without needing to understand vehicles or GPS.

Counting can be a query over geofence membership. The durable records in `EventRecording` provide the longitudinal archive, so this scope does not require an additional archiving workflow.

**Concrete types for BNP**

| Type | Proposed meaning |
| --- | --- |
| `UserId` | Identity of a reporting visitor, guide, or ranger. Existing account functionality supplies the link between accounts, phones, and vehicles. |
| `VehicleId` | Stable identity of one car, with its licence plate as an attribute. Multiple accounts or phones in that car resolve to the same vehicle. |
| `AnimalTypeId` | Identity of an animal category in an extensible catalogue. Adding an animal type adds catalogue data. |
| `SightingId` | Identity of one reported encounter. Separate encounters receive separate identities, including repeated encounters with the same animal. |
| `RegionId` | Identity of a management-defined geographic region. Its boundary can change while its identity remains stable. |
| `GeoPoint` | Latitude and longitude in a specified coordinate reference system, such as WGS84. |
| `GeoPolygon` | A valid geographic polygon representing a region’s boundary. |
| `Instant`, `Duration` | Occurrence/update times and elapsed periods. |
| `VehicleCount` | A nonnegative integer measured in distinct vehicles. |
| `Audience` | For this slice: `Visitors` and `ParkManagement`. Account roles determine audience membership. |
| `SpatialItem` | A tagged union: `VehiclePosition(VehicleId)` or `SightingLocation(SightingId)`. This lets one geofencing instance classify both kinds of location. |
| `ControlFeature` | A tagged union containing a vehicle marker, sighting marker, or region annotation. |

A sighting record would contain:

```text
Sighting {
    id: SightingId
    reporter: UserId
    animalType: AnimalTypeId
    location: GeoPoint
    observedAt: Instant
    receivedAt: Instant
}
```

`observedAt` is the phone-captured occurrence time used for the 24-hour rule. `receivedAt` records when the park system received the report, which remains useful if submission is delayed.

Animal markers retain the location of the recorded encounter. The requirements do not provide individual animal identities or continuous animal positions.

**Concept instantiations**

Seven concepts produce eight instances here because the visitor and control maps have different content.

| App instance | Concrete instantiation | Role and configuration |
| --- | --- | --- |
| `Spottings` | `EventRecording[UserId, AnimalTypeId, GeoPoint]` | Records every accepted sighting. The event identity produced by this instance is `SightingId`. Retains the complete history for management. |
| `VehiclePositions` | `PositionTracking[VehicleId, GeoPoint]` | Tracks all in-park cars, including the time of each latest position update. |
| `ParkZones` | `Geofencing[SpatialItem, RegionId]` | Holds management-defined polygons and classifies vehicle positions and sighting locations against them. |
| `RegionalLoads` | `Thresholding[RegionId]` | Receives each region’s distinct-vehicle count and management’s vehicle limit. |
| `RecentSpottings` | `TimeWindowing[SightingId]` | Uses `observedAt` with a moving window of 24 hours. |
| `SightingAccess` | `Sharing[SightingId, Audience]` | Shares every sighting with park management; shares sightings with visitors according to age and regional load. |
| `VisitorMap` | `MapAnnotating[SightingId]` | Displays sightings currently shared with visitors. |
| `ControlMap` | `MapAnnotating[ControlFeature]` | Displays vehicle positions, sightings, region boundaries, and count/limit annotations. Historical sightings remain accessible to management. |

Here, `SpatialItem` is particularly useful: it enables reuse of the same geofencing behavior for moving vehicles and fixed observation locations. Vehicle tags are counted; sighting tags are checked when deciding visibility.

**How the instances work together**

The following synchronizations supply the three requested functionalities without putting park-specific dependencies inside the reusable concepts.

| Trigger | Application synchronization |
| --- | --- |
| **Someone reports a sighting** | Record it in `Spottings`; share it with `ParkManagement`; supply its location to `ParkZones`; supply its timestamp to `RecentSpottings`; evaluate whether it should also be shared with `Visitors`. |
| **A vehicle position changes** | Update `VehiclePositions` and its position in `ParkZones`. Recalculate affected regional counts, supply them to `RegionalLoads`, update the control map, and reevaluate visitor visibility where load status changes. |
| **Management creates or edits a region or limit** | Update its boundary or threshold. Recalculate affected memberships, counts, and sighting visibility immediately. |
| **A sighting leaves the 24-hour window** | Withdraw visitor access and remove its visitor-map annotation. Its historical record and management access remain. |
| **A vehicle’s park exit is confirmed** | End its active tracking, remove its current geofence memberships and control-map marker, and recalculate affected loads. |

The visitor visibility rule can be expressed compactly:

```text
visitorVisible(sighting, now) =
    0 <= now - sighting.observedAt < 24 hours
    and no region containing sighting.location
        has vehicleCount >= vehicleLimit
```

The region test uses the **sighting’s recorded location**, independently of the reporter’s current location or the location of the visitor viewing the map.

For example, suppose a region has a limit of 20 vehicles. At 19 vehicles, its recent sightings are shared. When the twentieth vehicle arrives, visitor access to its recent sightings is withdrawn, and subsequent reports are retained for management. When the count falls below 20, still-recent sightings become shareable again under the recovery policy below.

**Policies I would adopt for the initial design**

The requirements leave several details open. I would make these choices explicit:

| Decision | Proposed policy |
| --- | --- |
| **Counting identity** | Count each active visitor vehicle once per containing region, regardless of its occupants or number of phones. Track staff vehicles on the control map; make any exemption from visitor counts explicit. |
| **Threshold equality** | A region is at limit when `count >= limit`. |
| **Overlapping regions** | A vehicle counts in every region containing it. A sighting is withheld if **any** containing region is at limit. |
| **Boundary points** | Treat points on a region boundary as inside that region. |
| **Previously shared sightings** | Withdraw current visitor access to existing sightings as well as withholding new ones when a region reaches its limit. |
| **Recovery** | Restore sharing when all containing regions fall below their limits, provided the sighting remains within 24 hours. This is a proposed interpretation; recovery is unspecified in the requirements. |
| **Control-room time range** | Default its live sightings layer to the last 24 hours, with access to older records through historical queries. The requirements explicitly impose 24 hours on visitor sharing; the control-room default is a design choice. |
| **Missing GPS updates** | Keep the latest known position and show its age. A timeout alone does not establish that a vehicle exited; counts based on stale positions should be identifiable as estimates. |

The visitor map and sighting-detail access should both use `SightingAccess`, so withholding affects what visitors can obtain.

Finally, this design implements the specified overload response: suppressing sightings discourages additional arrivals. Enforcing a physical vehicle cap would require a further admission protocol. The longitudinal archive supports animal monitoring, but repeated sightings can concern the same animal, so sighting totals alone do not establish population size.
