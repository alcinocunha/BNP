# Sol · Run 2 · Step 1 · GeolocatedReporting

GPT-6.1 Sol · [Original conversation](https://chatgpt.com/share/e/6b2a3045-de48-832b-b8b8-01a4d09a7c99) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest one reusable concepts that would be useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

I suggest **`GeolocatedReporting[Source, Subject]`**: a reusable behavior for contributing and retrieving observations associated with a place and time. This is my proposed abstraction, following the guidance to identify an independent activity with a clear purpose. [6.1040 Software Design](https://61040.github.io/fa26/background/identifying-concepts/)

| Element | Description |
| --- | --- |
| **Name** | **GeolocatedReporting** |
| **Parameters** | **Source**: the type of contributor, such as a person or tracking device. **Subject**: the type of thing being reported, such as an animal type or an identifiable vehicle. Coordinates and observation time are data supplied with each report. |
| **Purpose** | Make observations available as a shared history, allowing others to discover what was reported, where, and when. |
| **Operational principle** | A source submits a report about a subject at a particular location and time. A reader can subsequently retrieve reports matching a subject, geographic area, or time interval. Submitting another report adds an observation while preserving earlier reports. |

For example, someone reports a lion at location **L** at 10:00. Other readers can retrieve that observation. A later lion report at 10:30 adds another observation; it does not overwrite the first.

Its contribution to your requested functionality would be:

| Functionality | Application of the concept |
| --- | --- |
| **Sharing spottings** | Visitors and rangers contribute animal reports. The visitor map displays eligible reports from the preceding 24 hours. |
| **Park management and control centre** | Management retrieves the animal-report history for longitudinal analysis. Another instance can record vehicle positions, with the control display selecting each vehicle’s latest report. |
| **Visitor overload prevention** | Latest vehicle reports supply the positions used to count distinct vehicles inside each management-defined region. Repeated reports from one vehicle must count as one vehicle. |

**The regional visibility rule belongs in the coordination around this concept.** When occupancy reaches or exceeds a region’s limit, the application excludes that region’s sightings from visitor access while continuing to record them and make them available to management. The reporting concept itself remains independent of vehicle limits, visitor permissions, and the 24-hour display window.

Recognizable uses of this behavior in other apps include:

- **iNaturalist:** contributors record encounters with organisms, including when and where they occurred, and upload them for the community. [help.inaturalist.org](https://help.inaturalist.org/en/support/solutions/articles/151000192921-how-to-make-an-observation)
- **eBird:** birders submit observations associated with locations and dates; those reports support species maps, historical exploration, and research. [support.ebird.org](https://support.ebird.org/en/support/solutions/articles/48001158707)

This gives you one reusable building block spanning the three areas; region definition, occupancy calculation, and visibility control still need their own focused behaviors.
