# Sol · Run 1 · Step 1 · GeolocatedReporting

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23a5f9-b5dc-8333-bc7b-bbed8a3e130e) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest one reusable concepts that would be useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I suggest **GeolocatedReporting[Reporter, Subject, Location]**: a reusable concept for submitting and consulting observations tied to places and times.

This describes an independent activity with a purpose and an operational principle, following the concept-identification guidance. The name is my proposal, rather than a concept name taken from Jackson’s book. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

**Parameters** are types supplied when adopting the concept:

| Parameter | Meaning | Nature-park use |
| --- | --- | --- |
| `Reporter` | Who submits an observation | Visitor vehicle identifier or ranger identifier |
| `Subject` | What is reported | Animal type, such as lion or giraffe |
| `Location` | Where the observation occurred | GPS coordinates |

Each report also records an observation timestamp and has its own identifier.

**Purpose:** Allow people to preserve observations and make them available to others, preventing useful information from being lost or remaining known only to the observer.

**Operational principle:** A reporter observes a subject at a location and time, then submits a report. Others can subsequently find and consult that report by subject, location or time. A later observation produces another report, preserving the earlier observation for historical consultation.

For example, vehicle V17 reports a lion at location P at 10:15. Another visitor can consult that sighting shortly afterward, and park management can retrieve it months later.

**Application to your selected functionalities:**

| Functionality | Contribution of this concept |
| --- | --- |
| Sharing spottings | Records sightings that the visitor map can display, restricted to the last 24 hours. |
| Park management and control centre | Supplies sightings and their history for display and longitudinal analysis. |
| Visitor overload prevention | Provides reports whose visitor visibility can be restricted when their location falls within a region at or above its vehicle limit. Recording and management access continue. |

The **24-hour window and crowding restriction belong to the application’s coordination rules**. Keeping them outside the reporting concept preserves its reusability. Vehicle tracking, region definition and counting distinct vehicles require additional concepts; this one supplies the sighting records they help govern.

**Uses in other apps:** These illustrate the underlying behavior, with their own additional policies:

- **iNaturalist:** People record encounters with organisms at particular times and locations; observations can be searched by species, place and date. [help.inaturalist.org +1](https://help.inaturalist.org/en/support/solutions/articles/151000169927-what-is-an-observation-%C2%A0)
- **Waze:** Drivers submit geographically located road-hazard reports that can appear on the map for other drivers. [Waze Help](https://support.google.com/waze/answer/13739290?hl=en)
