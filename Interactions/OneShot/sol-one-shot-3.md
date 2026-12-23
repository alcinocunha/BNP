# One-shot catalogue · Sol · Run 3

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b239fa6-1a3c-8326-9628-9f48c0aca32c) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest a catalogue of reusable concepts that can be used to implement the desired functionalities, identifying their name, parameters, purpose, operational principle, and uses of that concept in other apps. Tell me what concrete types you would use in the app, and which instantiations of the concepts would you use.

## Assistant

I recommend **seven core concepts**: Reporting, Tracking, Geofencing, ThresholdMonitoring, Expiring, Sharing, and MapAnnotating. Two supporting concepts, CheckingInOut and RoleAuthorizing, handle vehicle presence and staff permissions.

This follows Jackson’s distinction between purposeful behaviors and domain entities: **Vehicle, AnimalType, Sighting, and Region are types used by concepts**. Each concept should remain understandable independently; application-specific synchronizations coordinate them. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

My proposal follows the [BNP requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit). The concept names and boundaries below are my design choices; the other apps illustrate comparable user-visible behaviors.

**The reusable catalogue**

Square brackets contain type parameters. An operational principle describes a characteristic sequence of actions and its outcome.

| Concept and parameters | Purpose | Operational principle | Use in another app |
| --- | --- | --- | --- |
| **Reporting[Reporter, Subject, Place]** | Preserve attributed observations so that events can be consulted later. | A reporter records observing a subject at a place and time. The system assigns the report an identity and retains it for subsequent consultation by subject, place, or period. | **iNaturalist** records observations with a taxon, location, observation date, and upload date. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000197664) |
| **Tracking[Entity, Position]** | Make an entity’s latest known whereabouts available. | Tracking begins for an entity. Successive timestamped position updates replace its current position; a reader can obtain the latest position and its age. Tracking can subsequently end. | **Google Maps** location sharing makes a device’s recent location available to others. [Google Maps Help](https://support.google.com/maps/answer/15437054?hl=en) |
| **Geofencing[Entity, Zone]** | Determine which entities occupy defined geographic areas. | An operator defines a zone’s boundary and supplies entity positions. Moving an entity or changing a boundary updates which entities are inside each zone. | **ArcGIS Velocity** evaluates tracked features against geographic areas, including changing areas of interest. [ArcGIS Velocity documentation](https://doc.esri.com/en/arcgis-velocity/12.2/analyze/geofencing-analysis.html) |
| **ThresholdMonitoring[Subject, Value]** | Recognize when a measured quantity reaches an unacceptable level. | An operator sets an upper threshold for a subject. Measurements update its status: the threshold is reached when the measurement is greater than or equal to it, and clears when the measurement falls below it. `Value` must support comparison. | **Grafana** lets operators set metric thresholds and displays when they are met or exceeded. [Grafana documentation](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-thresholds/) |
| **Expiring[Item]** | Stop treating an item as current after its useful lifetime. | An item is registered with a deadline. It remains active before that deadline and becomes inactive when the deadline arrives. This concept manages temporal eligibility. | **Signal Stories** become unavailable after 24 hours. [Signal Support](https://support.signal.org/hc/en-us/articles/5008009166234-Stories) |
| **Sharing[Item, Audience]** | Make an item available to selected audiences, with reversible disclosure. | An item is shared with an audience, whose members can then access it. Withdrawing that share prevents subsequent access through it; sharing can later be restored. | **Google Drive** allows access to be granted to selected recipients and subsequently removed. [Google Drive Help](https://support.google.com/drive/answer/7166529?co=GENIE.Platform%3Ddesktop&hl=en) |
| **MapAnnotating[Item]** | Let people locate and inspect items through their spatial relationships. | Items are placed on a map using geometries and labels. Users inspect their locations and details; changing or removing an annotation updates the map. | **Google My Maps** supports labeled markers, layers, and editable geographic shapes. [My Maps Help +1](https://support.google.com/mymaps/answer/3024925?hl=en) |
| **CheckingInOut[Entity, Site]** — supporting | Distinguish entities currently present from those that have departed. | An entity checks into a site, opening a visit and appearing in its present set. Checking out closes that visit and removes the entity from current presence. | **Envoy Visitors** uses sign-in and sign-out records to establish who is currently on site. [Envoy Help Center](https://envoy.help/en/articles/3329701-how-to-sign-out-visitors) |
| **RoleAuthorizing[Actor, Role, Permission]** — supporting | Restrict privileged operations to appropriate actors. | An administrator gives permissions to roles and assigns roles to actors. An actor can perform operations permitted by their assigned roles; removing an assignment removes those permissions. | **GitHub** assigns organization roles that confer different sets of permissions. [GitHub Docs](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization) |

Two distinctions matter here:

- **Reporting preserves the observation; Sharing controls its audience; Expiring controls whether it remains current.** A sighting can stop appearing to visitors while its report remains available for historical analysis.
- **Geofencing establishes membership; ThresholdMonitoring interprets a measurement.** Vehicle counts are queries over geographic membership, so a separate Counting concept adds little at this stage.

**Concrete application types**

I would distinguish the account submitting information from the vehicle counted as a visitor.

| Type | Concrete choice |
| --- | --- |
| `AccountId` | An opaque identifier for a visitor or staff account. Visitor accounts are associated with their current vehicle. |
| `VehicleId` | An opaque identifier linked to a licence registration, represented as jurisdiction plus plate number. Several phones/accounts can refer to the same vehicle. |
| `DeviceId`, `PhoneNumber` | Registered location sources and contact details. Select one active tracking source per vehicle to avoid conflicting phone positions. |
| `ParkId` | A park identifier; initially one value representing BNP. |
| `VisitId`, `Visit` | A visit identity and record containing vehicle, park, entry/exit times, and visit category such as `Visitor` or `ParkService`. Permit one active visit per vehicle in the park. |
| `AnimalTypeId` | A stable identifier referencing an extensible catalogue of animal types, optionally with a parent classification. Adding another animal type adds catalogue data. |
| `SightingId`, `Sighting` | The report identity exported by Reporting, and its record: reporter, animal type, observed position, `observedAt`, and `receivedAt`. |
| `GeoPoint`, `GeoArea` | WGS84 latitude/longitude; a validated polygon or multipolygon, allowing arbitrary and overlapping regions. GPS fixes also carry a timestamp and accuracy. |
| `RegionId` | A stable identifier for a management-defined area. Its boundary can change without changing its identity. |
| `Instant`, `Duration`, `VehicleCount` | UTC timestamps, elapsed durations, and nonnegative integers. The visitor sighting lifetime is `24 hours`. |
| `Audience` | Initially `{Visitors, ControlCentre}`. These designate recipients of sighting information. |
| `Role`, `Permission` | Proposed roles: `Visitor`, `Ranger`, `Controller`, `ParkManager`. Permissions include reporting sightings, reading visitor/control feeds, reading vehicle positions/history, and changing regions/limits. |
| `ControlMapItem` | A tagged union: `Sighting(SightingId)`, `Vehicle(VehicleId)`, or `Region(RegionId)`. This prevents identities from different domains being confused. |

A sighting’s position is a **snapshot taken when the observation occurs**. It stays fixed as the reporting vehicle moves.

**The concept instantiations**

| Instance name | Instantiation | Application-specific use |
| --- | --- | --- |
| `AnimalReports` | `Reporting[AccountId, AnimalTypeId, GeoPoint]` | Records every sighting, including those withheld from visitors. Its retained records constitute the longitudinal archive. |
| `CarLocations` | `Tracking[VehicleId, GeoPoint]` | Maintains the latest position of every active car in the park. |
| `VehicleRegions` | `Geofencing[VehicleId, RegionId]` | Determines which regions contain each car. Counts use the subset with active visitor visits. |
| `SightingRegions` | `Geofencing[SightingId, RegionId]` | Determines which management regions contain each sighting’s recorded position. |
| `RegionLimits` | `ThresholdMonitoring[RegionId, VehicleCount]` | Holds each region’s configured maximum and current vehicle count. |
| `RecentSightings` | `Expiring[SightingId]` | Sets each sighting’s deadline to `observedAt + 24 hours`. |
| `SightingAccess` | `Sharing[SightingId, Audience]` | Makes reports available to the control centre and maintains conditional visitor access. |
| `VisitorMap` | `MapAnnotating[SightingId]` | Shows sightings currently shared with visitors. |
| `ControlMap` | `MapAnnotating[ControlMapItem]` | Shows car positions, sightings, and region boundaries labeled with counts and limits. Historical sightings can be selected from the archive. |
| `ParkPresence` | `CheckingInOut[VehicleId, ParkId]` | Establishes which vehicles currently have an active visit. |
| `ParkAuthority` | `RoleAuthorizing[AccountId, Role, Permission]` | Controls management operations and access to control-centre information. |

The two Geofencing instances are a useful example of reuse: they provide identical behavior for two different entity types. The application sends region definitions and boundary changes to both.

Sharing and RoleAuthorizing also answer different questions: **which audience receives this sighting**, and **which operations may this account perform**.

**How the instances work together**

These coordination rules belong to the park application. The reusable concepts remain unaware of each other.

1. **When a sighting is submitted**, record it durably in `AnimalReports`, register its fixed position in `SightingRegions`, and set its expiration deadline. Share it with the control centre regardless of congestion. Evaluate whether it qualifies for visitor sharing.
2. **When a vehicle position changes**, update `CarLocations`, its control-map marker, and `VehicleRegions`. Recalculate affected regions’ counts using distinct vehicles with active visitor visits.
3. **When a count, limit, boundary, or visit status changes**, update the threshold status and reevaluate visitor sharing for affected sightings. This includes sightings already displayed.
4. **When a sighting expires**, withdraw visitor access and remove its visitor-map annotation. Its report remains in `AnimalReports`.
5. **When authorized staff consult history**, query the retained reports by time, animal type, or recorded location. Visitor expiration and congestion suppression do not remove these records.

The central application rule is:

```math
\operatorname{visibleToVisitors}(s,t)
=
\operatorname{recent}(s,t)
\land
\neg\exists r\,
\left(
\operatorname{inside}(s,r)
\land
N(r,t)\geq \operatorname{capacity}(r)
\right)
```

Here:

- `recent(s,t)` means $s.observedAt \leq t < s.observedAt + 24h$.
- $N(r,t)$ counts **distinct active visitor vehicles** whose latest accepted positions lie inside region $r$.
- $r$ ranges over management-defined regions.

This rule governs visitor data access as well as map annotations, so withholding takes effect throughout the visitor interface.

For requirements that leave room for interpretation, I would adopt these choices:

- **Overlapping regions:** a full region suppresses every sighting inside it, even when another containing region has spare capacity. Count boundary points as inside.
- **Existing sightings:** reaching capacity removes already-visible sightings as well as withholding new ones. When occupancy drops, still-recent sightings become visible again.
- **Vehicle categories:** show all cars in the control centre; count visitor vehicles toward visitor limits.
- **Position freshness:** assume ongoing GPS updates. Mark stale positions as last-known and counts as uncertain; missing updates alone do not establish departure.

For example, a lion sighting appears while its region contains 19 vehicles against a limit of 20. The twentieth arrival causes its visitor share to be withdrawn. A departure restores it while it remains under 24 hours old. Throughout, the control centre retains access.

The stated overload mechanism is **information withholding**. A strict entry cap would require an additional admission-control concept. Likewise, the archive supports animal-population analysis, but its records represent sightings; estimating distinct animals or population sizes would require further analysis.
