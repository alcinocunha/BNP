# Astra · Run 1 · Step 1 · OccupancyMonitoring

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b23a8f7-deb0-8329-bba2-1668534f03f2) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest one reusable concepts that would be useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

#### Concept — `OccupancyMonitoring[Zone, Occupant]`

I would recommend **OccupancyMonitoring** as a reusable concept for the nature park app. It is particularly useful for visitor overload prevention, while also supporting the control centre and the selective sharing of animal sightings.

Following Daniel Jackson’s concept design approach, the concept describes an independent, purposeful behaviour that can be reused across different application domains. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

##### Parameters

| Parameter | Description | Nature park instantiation |
| --- | --- | --- |
| `Zone` | A bounded area whose occupancy is monitored. | A geographical region of the park. |
| `Occupant` | An identifiable entity that can enter or leave a zone. | A visitor's vehicle. |

The maximum occupancy is a configurable property of each zone.

##### Purpose

Enable operators to determine how many occupants are currently present in a zone and whether its capacity has been reached, helping prevent overcrowding.

##### Operational principle

An operator defines a zone and establishes its maximum occupancy. As occupants enter and leave the zone, its occupancy count is updated. When the count reaches or exceeds the maximum, the zone is considered full. When the count falls below the maximum, the zone is considered available again.

##### Application to the nature park

The concept would be instantiated as `OccupancyMonitoring[Region, Vehicle]`.

For example, park management defines a region with a maximum capacity of 20 vehicles.

1. With 19 vehicles present, visitors can see recent animal sightings in that region.
2. A twentieth vehicle enters, and the region becomes full.
3. The visitor map hides sightings from that region.
4. The control centre continues displaying vehicle positions, occupancy and sightings. All sightings remain archived for longitudinal analysis.
5. When a vehicle leaves, the region becomes available again.

I assume that sightings less than 24 hours old become visible again when occupancy drops below the limit, since the requirements leave this behaviour unspecified.

##### Uses in other applications

| Application | Use of the concept |
| --- | --- |
| **Genetec AutoVu Free-Flow** | Monitors vehicles entering and leaving parking zones and detects when capacity thresholds are reached. [Administrator guides +1](https://techdocs.genetec.com/r/en-US/Security-Center-Administrator-Guide-5.12/How-parking-zone-occupancy-is-calculated) |
| **Cisco Spaces** | Monitors real-time occupancy and configurable capacity thresholds for buildings, floors and individual zones. [Cisco Spaces](https://spaces.cisco.com/smart-spaces-apps-live-occupancy/) |

##### Why this is a good reusable concept

OccupancyMonitoring has a single, well-defined purpose and can operate independently of wildlife sightings, GPS technology and map displays.

An important design decision is to keep **the suppression of sightings outside this concept**. That behaviour belongs to the coordination between occupancy monitoring and sighting sharing.

This preserves the independence and reusability of the concept, consistent with Jackson's theory. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)
