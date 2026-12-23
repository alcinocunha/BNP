# Sol · Run 1 · Step 3 · SelectiveSharing

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b23a856-7fc0-8331-bb05-3b9b39c3965b) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. I already thinking of using a GeolocatedReporting[Reporter, Subject, Location] concept whose purpose is to "Allow people to preserve observations and make them available to others, preventing useful information from being lost or remaining known only to the observer." and a OccupancyMonitoring[Entity, Location] concept whose purpose is to "Allow operators to recognize when an area has reached its intended occupancy limit, preventing overcrowding from going unnoticed.". If these concepts are not enough, suggest one more reusable concept that you think would be really useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I would keep your two concepts and add **`SelectiveSharing[Item, Audience]`**. Their purposes cover preserving observations and recognizing crowding; the missing behavior is **changing who can see an observation while retaining it**.

That distinction matters in your [requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit): reaching a region’s limit stops visitor access to sightings, while management continues collecting them.

The linked guidance recommends identifying an independent activity with a purpose and an operational principle, then generalizing it beyond the motivating application. Selective sharing offers that reusable activity. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

**Proposed concept**

| Element | Definition |
| --- | --- |
| **Name** | `SelectiveSharing[Item, Audience]` |
| **Parameters** | `Item`: information whose visibility can be controlled. `Audience`: a recipient group to which access can be granted or withdrawn. |
| **Purpose** | Allow information to be made available to selected audiences and subsequently withheld, preventing unwanted disclosure while preserving the information for continued use. |
| **Operational principle** | A custodian shares an item with an audience, whose members can then view it. The custodian can withdraw that sharing, after which the audience can no longer retrieve the item through the service. The item remains stored, and access granted to other audiences continues. Sharing can subsequently be restored. |

For the park, instantiate it as **`SelectiveSharing[Sighting, ParkAudience]`**, with audiences such as `Visitors` and `ParkManagement`. Withdrawal controls subsequent access; it cannot erase information someone has already seen.

**How the three concepts divide the work**

| Concept | Responsibility in this app |
| --- | --- |
| `GeolocatedReporting[Reporter, Subject, Location]` | Record observations with reporter, subject, observation time, and location; preserve the complete history for longitudinal use. |
| `OccupancyMonitoring[Entity, Location]` | Maintain current vehicle positions, count distinct vehicles within management-defined regions, and compare those counts with configured limits. |
| `SelectiveSharing[Item, Audience]` | Maintain which audiences may access each sighting, allowing visitor access to change independently of management access and retention. |

For `OccupancyMonitoring`, count **vehicles rather than reporting phones or accounts**. To support the control-centre display, its mechanism should expose each vehicle’s latest known position as well as regional counts. These responsibilities need to appear in its eventual operational principle; its purpose statement alone does not establish them.

**The park-specific coordination**

Jackson’s guidance keeps concepts independent and coordinates their behavior through composition. Accordingly, the crowding rule belongs in the application’s synchronizations rather than inside the reusable sharing concept. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

A representative scenario is:

1. A visitor records a sighting. It is retained and made available to park management.
2. While it is less than 24 hours old and its location lies outside every region at or above capacity, it is also shared with visitors.
3. A region reaches its limit. Visitor sharing is withdrawn for sightings located within it, including previously visible sightings. New sightings there remain available to management.
4. After 24 hours, a sighting loses visitor visibility while remaining in the longitudinal record.

This separates **the observation’s lifetime** from **its visibility to visitors**. The control-centre screen combines management-visible sightings with current vehicle positions; the screen itself need not become another concept.

I would also restore visitor sharing when occupancy drops below the limit, provided the sighting is still within the 24-hour window. That is a proposed policy choice: the requirements do not explicitly specify restoration. If regions overlap, a full region should be sufficient to withhold a sighting.

**Uses in other apps**

These applications exhibit the reusable sharing behavior, although they use different terminology:

| App | Items and audiences | Corresponding behavior |
| --- | --- | --- |
| Google Drive | Files; selected people or groups | Grant access and later remove it while retaining the file. [Google Workspace Learning Center](https://support.google.com/a/users/answer/9310248?hl=en) |
| Flickr | Photos/videos; public, friends, or family | Change an existing item’s audience through its privacy settings while retaining the content. [Flickr Help Center](https://www.flickrhelp.com/hc/en-us/articles/4404078163732-Change-your-privacy-settings) |
