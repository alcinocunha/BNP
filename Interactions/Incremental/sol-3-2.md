# Sol · Run 3 · Step 2 · EventLogging

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a371c-860c-8327-98f0-f633c4effd93) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I am already thinking of using a <strong>Geofencing[Entity]</strong>concept whose purpose is to "Let users determine which tracked entities are within designated geographic areas, avoiding the need to inspect individual positions manually.". If this concept is not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would **keep `Geofencing[Entity]` and add `EventLogging[Event]`**. Geofencing provides spatial membership, but it does not preserve sightings or determine which observations visitors may see.

That separation fits the guidance: each concept should describe a purposeful behavior that can be understood independently, with application behavior emerging through composition. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

Your geofencing purpose is suitable. Its **operational principle** could be:

> A user defines geographic areas. As positions are supplied for tracked entities, the concept updates which entities are inside each area. Users can inspect the resulting membership.

Use it with **vehicles**, counting each vehicle once regardless of how many phones its occupants register. The same spatial-membership behavior can classify **sighting locations**; these represent where observations occurred, rather than current animal positions.

**The additional concept I recommend**

| Element | Definition |
| --- | --- |
| **Name** | `EventLogging[Event]` |
| **Parameter** | `Event`: the type of occurrence-specific information being recorded. For this app, instantiate it with sighting data such as animal type, GPS location, and reporter. |
| **Purpose** | Let users preserve and consult a history of occurrences, preventing past information from being lost when it ceases to be current. |
| **Operational principle** | A person or system records an occurrence with its time and details, creating a distinct entry in a growing history. Readers can subsequently retrieve entries for a chosen period. Retrieving a recent subset leaves older entries available in the history. |

This describes a recognizable activity—recording occurrences and later consulting their history—without depending on parks, animals, maps, or geofencing.

**How I would apply the two concepts**

The crucial distinction in your [requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit) is that **a sighting must remain recorded even when visitors cannot see it**.

| Functionality | Contribution |
| --- | --- |
| Sharing sightings | Record every sighting using `EventLogging[Sighting]`; select entries from the last 24 hours for the visitor map. |
| Control centre | Combine recorded sightings with supplied vehicle positions; use geofencing membership to show regional vehicle counts. |
| Longitudinal monitoring | Consult the sighting history across longer periods, independently of the visitor map’s time window. |
| Overload prevention | Compare each region’s vehicle count with its configured limit. Withhold sightings located in regions whose count has reached or exceeded that limit, while retaining their log entries. |

The **limit and withholding rule belong in the application’s composition policy**. Keeping them there lets EventLogging remain useful without geographic areas, and Geofencing remain useful without sightings or publication rules.

**Uses of the same concept in other apps**

These are my examples of the same underlying record-and-retrieve behavior:

- **GitHub’s organization audit log:** records actions, actors, and times, allowing administrators to retrieve events using filters and date ranges. [GitHub Docs](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization)
- **AWS CloudTrail:** records account activity and supports inspecting and filtering event history; longer-term recording can use trails or event data stores. [AWS CloudTrail](https://docs.aws.amazon.com/en_en/awscloudtrail/latest/userguide/view-cloudtrail-events-console.html)

One policy detail to settle later is whether overcrowding also hides previously shared sightings, and whether withheld sightings become visible when vehicle numbers fall. Neither choice needs to change the two concepts.
