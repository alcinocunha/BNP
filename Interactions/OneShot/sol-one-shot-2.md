# One-shot catalogue · Sol · Run 2

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b239f92-e3d8-832c-ba73-9612e84e1eb1) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest a catalogue of reusable concepts that can be used to implement the desired functionalities, identifying their name, parameters, purpose, operational principle, and uses of that concept in other apps. Tell me what concrete types you would use in the app, and which instantiations of the concepts would you use.

## Assistant

I recommend **six core concepts**, supported by **CheckingIn** and **RoleAuthorizing**. The central design choice is to separate **recording a sighting** from **making it visible to visitors**: crowding and age affect visibility, while the control centre retains the record.

Following Jackson’s approach, these are independently understandable behaviours with purposes and operational principles. `Vehicle`, `AnimalType`, and `Region` are domain types; the control-centre display is a view assembled from several concepts. The concepts remain independent, with application-specific synchronizations connecting them. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

From the [requirements document](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit), the relevant commitments are:

- Visitors see sightings from the preceding 24 hours.
- The control centre sees sightings and vehicle positions, and retains longitudinal sighting data.
- Management defines regions and their vehicle limits.
- Reaching a region’s limit suppresses visitor access to its sightings.

The specified overload mechanism discourages further arrivals by withholding information. It does not enforce an entry limit, so an admission or reservation concept is unnecessary for this scope.

The following is my proposed reusable catalogue. Names in brackets are **type parameters**; durations, thresholds, coordinates, and timestamps are values. The examples demonstrate related behaviours in existing products, rather than claiming that those products use this exact decomposition.

| Concept and parameters | Purpose | Operational principle | Uses in other apps |
| --- | --- | --- | --- |
| **ObservationRecording[Observer, Subject, Observation, Place]** | Preserve reports of encounters so they can be consulted later, independently of their immediate distribution. | An observer records encountering a subject at a place and time, obtaining an observation identifier. The record remains available for subsequent retrieval by subject, place, or time. | iNaturalist records encounters with organisms, including when and where they occurred. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000192921) |
| **Tracking[Entity, Position]** | Maintain an entity’s latest known position so users can locate it as it moves. | Tracking begins for an entity; successive timestamped updates replace its current position. A viewer can retrieve the latest position and its age. Tracking can subsequently stop. | ArcGIS Field Maps uploads workers’ locations and exposes their last known positions to authorized viewers. [ArcGIS Field Maps documentation](https://doc.esri.com/en/arcgis-field-maps/latest/prepare-maps/enable-location-sharing.html) |
| **Geofencing[Region]** | Give a named geographical boundary a consistent meaning across spatial decisions. | An operator defines a region’s boundary. Positions can then be classified as inside or outside it. Reshaping the boundary changes subsequent classifications. | ArcGIS Field Maps supports geographical areas whose entry and exit affect location sharing. [ArcGIS Field Maps documentation](https://doc.esri.com/en/arcgis-field-maps/latest/prepare-maps/enable-location-sharing.html) |
| **CapacityMonitoring[Resource, Occupant]** | Reveal how occupied a resource is relative to its configured capacity. | An operator sets a capacity. As occupants join or leave the resource’s occupant set, its count changes. The concept reports the count, remaining capacity, and whether the limit has been reached. It continues counting above the limit. | Cisco Meraki provides area occupancy monitoring; Cisco’s IoT dashboard also supports configured people-count and vehicle-count thresholds. [Cisco Meraki Documentation +1](https://documentation.meraki.com/IoT/MV_-_Smart_Cameras/Operate_and_Maintain/Video_Analytics/MV_Presence_Analytics) |
| **Expiring[Item]** | Limit an item’s eligibility to a defined lifetime, preventing outdated items from remaining active. | An item is registered with an expiry time. It is active before that time and inactive afterwards. Expiry does not require destroying the underlying content. | Snapchat Stories illustrate content whose normal viewing lifetime is 24 hours. [Snapchat Support](https://help.snapchat.com/hc/en-gb/articles/7012308547092-How-do-I-view-a-friend-s-Story-on-Snapchat) |
| **Publishing[Item, Audience]** | Make an item available to a chosen audience, with the ability to withdraw access independently of retaining the item. | An item is published to an audience, whose members can then retrieve it. Withdrawing that publication ends their access while leaving the underlying item intact. | Google Drive supports sharing an existing file with people or groups and later removing their access. [Google Workspace Learning Center](https://support.google.com/a/users/answer/9310248?hl=en) |
| **CheckingIn[Subject, Venue, Visit]** — supporting | Distinguish current attendance from past attendance. | A subject checks into a venue, opening a visit. Checking out closes that visit. The current-attendance query contains subjects with open visits. | Envoy creates visit records at sign-in and closes them at sign-out, supporting an up-to-date attendance view. [Envoy Help Center +1](https://envoy.help/en/articles/3329696-how-to-sign-in-visitors) |
| **RoleAuthorizing[User, Role, Permission]** — supporting | Give users the capabilities appropriate to their responsibilities. | An administrator associates permissions with roles and assigns roles to users. Users obtain those permissions while the assignments remain in effect. | GitHub assigns roles containing different sets of permissions to users and teams. [GitHub Docs](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization) |

**CapacityMonitoring knows nothing about maps.** It receives occupants associated with opaque resource identifiers. Likewise, Publishing knows nothing about animals or crowding, and Expiring knows nothing about publication. This preserves reuse: application synchronizations supply those connections.

For concrete types, I would use the following. Their attributes describe the application’s data; the concepts above own the relevant behaviours.

| Concrete type | Proposed meaning |
| --- | --- |
| `UserId` | Stable account identifier. Existing account registration associates it with phone numbers and its current vehicle visit. A reporting account remains distinct from the vehicle being counted. |
| `VehicleId` | Stable vehicle identifier, associated with a normalized licence plate and issuing jurisdiction. Several phones can refer to the same vehicle. |
| `ParkId` | Park identifier; initially there is one value, `BNP`. |
| `VisitId` | Identifier for one vehicle’s stay. Its application context includes the vehicle, park, participating accounts, and `VisitKind = VisitorVehicle or ParkServiceVehicle`. |
| `AnimalTypeId` | Identifier referencing an extensible catalogue of animal types. Lions, butterflies, and future additions are catalogue entries rather than separate software classes. |
| `SightingId` | Identifier of one observation. Its recorded information includes reporter, animal type, geographical point, observation time, and receipt time. |
| `RegionId` | Identifier of a management-defined area. Its boundary belongs to Geofencing; its capacity belongs to CapacityMonitoring. |
| `GeoPoint`, `GeoPolygon` | WGS84 coordinates and a polygonal boundary, supporting arbitrary management-defined regions. |
| `Instant`, `Duration` | UTC timestamps and elapsed durations. Observation time and server receipt time remain distinct. |
| `Audience` | Initially `Visitors` and `ControlCentre`. These are audiences for publication, rather than individual recipients. |
| `Role`, `Permission` | Roles such as `Visitor`, `Ranger`, `ControlOperator`, and `ParkManager`; permissions such as `SubmitSighting`, `ReadVisitorSightings`, `ReadControlData`, `ReadHistory`, `ManageRegions`, and `SetLimits`. |

I would enforce **at most one open visit per vehicle in the park**. This ensures that several registered phones cannot turn one car into several visitors. A vehicle’s tracking updates should also have one designated location source at a time.

I would use `AnimalTypeId` as the observation’s subject because the brief supports identifying animal types. Identifying and following particular individual animals would require an additional requirement.

These are the concrete concept instantiations I would start with:

| Instance name | Instantiation | Application configuration |
| --- | --- | --- |
| `Sightings` | `ObservationRecording[UserId, AnimalTypeId, SightingId, GeoPoint]` | Retains every accepted sighting for longitudinal queries, including sightings withheld from visitors. |
| `VehicleLocations` | `Tracking[VehicleId, GeoPoint]` | Tracks both visitor and park-service vehicles for the control centre. |
| `ManagementRegions` | `Geofencing[RegionId]` | Stores the regions drawn by park management. |
| `RegionalLoads` | `CapacityMonitoring[RegionId, VehicleId]` | Counts distinct visitor vehicles within each region; each region has its own nonnegative limit. |
| `RecentSightings` | `Expiring[SightingId]` | Each sighting expires at `observedAt + 24 hours`. |
| `SightingPublications` | `Publishing[SightingId, Audience]` | Control-centre publication persists; visitor publication follows the age and crowding rules below. |
| `ParkVisits` | `CheckingIn[VehicleId, ParkId, VisitId]` | Establishes which vehicles are currently attending BNP. Checkout closes attendance without deleting historical sightings. |
| `ParkAccess` | `RoleAuthorizing[UserId, Role, Permission]` | Restricts control data and management actions to the appropriate staff roles. |

`24 hours` is a value supplied to the expiry behaviour, and a region’s maximum vehicle count is a configurable value. Neither should become a type parameter.

The application then composes these instances through the following synchronizations:

| Trigger | Coordinated behaviour |
| --- | --- |
| A user submits a sighting | Record it durably in `Sightings`; register its expiry; publish it to `ControlCentre`; determine whether it qualifies for visitor publication. |
| A vehicle checks in or out | Update attendance and tracking activity, then recompute affected regional occupant sets. |
| A vehicle’s position changes | Use Geofencing to determine its region memberships. If it is an attending visitor vehicle, update the corresponding occupant sets in CapacityMonitoring. |
| Management changes a boundary or limit | Recompute affected memberships, capacity states, and visitor publications. |
| A region becomes full | Withdraw visitor publication of sightings located within it. Keep recording new sightings and keep control-centre access. |
| A region falls below its limit | Republish its sightings that remain within the 24-hour window. |
| A sighting expires | Withdraw its visitor publication while preserving its historical record. |

The visibility policy can be stated precisely:

```math
\begin{aligned}
N(r) &= \left|\{v \mid v\text{ is an attending visitor vehicle located in }r\}\right|\\
Full(r) &= N(r)\geq Limit(r)\\
Recent(s,t) &= 0\leq t-ObservedAt(s)<24\text{ hours}\\
VisitorVisible(s,t) &= Recorded(s)\land Recent(s,t)\\
&\quad{}\land\neg\exists r\,\bigl(Contains(r,Location(s))\land Full(r)\bigr)
\end{aligned}
```

These are **application composition rules**, rather than logic embedded inside an individual reusable concept.

Several choices deserve explicit treatment:

- **Suppression is dynamic.** I recommend hiding both existing and newly submitted sightings while a region is full. When occupancy drops, still-recent sightings reappear. The brief does not specify whether withholding should persist after crowding subsides.
- **Overlapping regions all apply.** A vehicle counts once in each containing region. A sighting is withheld if *any* containing region is full. I would treat boundary points as inside.
- **Limits use “greater than or equal.”** Counts can exceed the limit because this mechanism does not block entry. A zero limit immediately suppresses visitor publication.
- **Sightings use their recorded location.** Moving the reporting vehicle does not move its earlier sighting.
- **Location freshness matters.** A disconnected phone creates uncertainty about the car’s position. The control display should show the age of its last fix; missing updates should not silently mean that a vehicle has left.
- **Withdrawal applies to data access as well as markers.** Visitor-facing queries must apply the policy, and displayed markers must update promptly when eligibility changes.

The control-centre map can therefore combine vehicle positions, sightings, region boundaries, and occupancy figures. Its historical view queries the retained observations without the visitor publication restrictions. I would default its live sighting layer to 24 hours while allowing staff to select older periods.

I would keep **Archiving** out of the initial catalogue: recording every sighting durably already supplies the required history, without introducing a separate move-to-archive workflow. Likewise, map rendering and the supplied `GPSController` and `Canvas` classes are implementation choices. Notifications, subscriptions, image recognition, and emergency dispatch remain outside this proposal.
