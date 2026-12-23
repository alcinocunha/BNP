# Sol · Run 2 · Step 2 · RegionalOccupancy

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a318c-a044-8327-ac9a-03cae2f60e0b) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a <strong>GeolocatedReporting[Source, Subject]</strong>concept whose purpose is to "Make observations available as a shared history, allowing others to discover what was reported, where, and when.". If this concept is not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep **`GeolocatedReporting[Source, Subject]`** and add **`RegionalOccupancy[Entity]`**. Reporting provides the observation history; regional occupancy supplies the missing behavior of counting vehicles within defined regions and detecting when their limits are reached.

This follows the guidance’s distinction between a purposeful behavior and an entity or screen. Each concept should remain understandable independently, with application rules coordinating them. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Your [requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit) make that separation useful: crowding changes which sightings visitors can see, while management continues collecting every sighting.

**The additional concept I propose:**

| Element | Definition |
| --- | --- |
| **Name** | `RegionalOccupancy[Entity]` |
| **Parameter** | `Entity`: the type of identifiable thing being counted. Here, instantiate it with `Vehicle`. Region boundaries and numerical limits belong to the concept’s state. |
| **Purpose** | Enable operators to recognize when geographic regions have reached their occupancy limits, so they can respond to crowding. |
| **Operational principle** | An operator defines a geographic region and its occupancy limit. As entities’ locations are updated, the concept maintains the distinct entities currently inside each region and their count. A region becomes full when its count reaches or exceeds its limit; when entities leave and the count drops below the limit, it ceases to be full. Editing a boundary or limit updates the corresponding occupancy status. |

For example, an operator defines a region with a limit of 20. When the twentieth vehicle enters, the region becomes full. Further position updates from that same vehicle leave the count at 20. When one vehicle leaves, the count becomes 19 and the region ceases to be full.

Its single concern is **occupancy relative to regional limits**. It can operate without knowing anything about animals, sightings, or sharing.

**How the two concepts cover your scope:**

| Functionality | Concept use |
| --- | --- |
| Record animal sightings | `GeolocatedReporting[Reporter, AnimalType]` records each observation’s source, subject, location, and time. |
| Preserve longitudinal sighting data | Keep the complete animal-report history, including sightings hidden from visitors. |
| Show vehicle positions | Use another instance, `GeolocatedReporting[Tracker, Vehicle]`, receiving regular location reports. Display the latest observation for each vehicle. |
| Define regions, set limits, and display vehicle counts | `RegionalOccupancy[Vehicle]` maintains region boundaries, limits, membership, counts, and full status. |
| Suppress sightings in crowded regions | An application rule combines animal reports with regional occupancy. |

The synchronization is straightforward: **each new vehicle-position report updates that vehicle’s position in `RegionalOccupancy`**. Count vehicle identities, so several phones travelling in one vehicle still represent one visitor.

For sharing, I would adopt this rule:

> A sighting is visible to visitors when it is less than 24 hours old and its recorded location lies in no currently full region. Every sighting remains available in management’s history.

This is a proposed interpretation of the requirements: existing map sightings disappear when their region becomes full and become visible again if occupancy falls while they are still recent. With overlapping regions, any full region containing the sighting suppresses it.

Keeping this rule in the application composition preserves the concepts’ independence: reporting retains observations; occupancy determines regional load. The control-centre display presents their combined results.

**Reuse in other apps**

These products provide precedents for the underlying occupancy behavior; the configurable limit comparison is the adaptation proposed here.

| App | Related use |
| --- | --- |
| **Wialon fleet management** | Displays geographic zones with the current number and list of tracked vehicles inside each zone. [Help center](https://help.wialon.com/en/wialon-hosting/user-guide/monitoring-system/dashboard) |
| **Verkada Command** | Aggregates people or vehicle movements to display current occupancy across defined spaces, supporting facility and traffic management. [verkada.com](https://www.verkada.com/blog/new-occupancy-trends-dashboard/) |

Two details deserve attention during elaboration: “current” occupancy depends on sufficiently fresh vehicle-location reports, and hiding sightings can discourage crowding but cannot guarantee that vehicles stay below the limit.
