# Astra · Run 3 · Step 1 · FilteredSharing

GPT-6.3 Astra · [Original conversation](https://chatgpt.com/share/e/6b2a45de-a410-8325-b1d3-ae93c292db11) · [Interaction index](../README.md)

## User

I would like to design a app for a nature park (see requirements at <https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7>) using Daniel Jackson's Concept Design theory, as introduced by his book "The Essence of Software". More specifically, I want to focus on the sharing spottings (minus notifications), park management and control center, and visitor overloading prevention functionalities (assume visitor is a vehicle). For the moment I would like to identify which concepts to use. More information about the process of identifying concepts be found at <https://61040.github.io/fa26/background/what-a-concept-is/> <https://61040.github.io/fa26/background/identifying-concepts/>. Suggest one reusable concepts that would be useful to implement the desired functionalities, identifying its name, parameters, purpose, operational principle, and uses of that concept in other apps.

## Assistant

#### Concept — `FilteredSharing[Item, Audience]`

I would suggest **FilteredSharing** because it addresses a concern common to all three functionalities in your [nature park requirements](https://docs.google.com/document/d/1td7IybhzwStgB4tDpGKYguTWZudkEzjmzISthl8k0FU/edit?tab=t.0#heading=h.53p782cn34r7).

Following Jackson’s Concept Design approach, the concept captures an independent, reusable behaviour with a single purpose, abstracted from the park-specific domain. [6.1040 Software Design +1](https://61040.github.io/fa26/background/what-a-concept-is/)

##### 1. Parameters

| Parameter | Description | Nature park instantiation |
| --- | --- | --- |
| `Item` | The type of information being shared. | Animal spotting |
| `Audience` | The type of recipient with whom information can be shared. | Visitor or park management |

##### 2. Purpose

Allow different audiences to access information according to predefined conditions, preventing inappropriate disclosure while preserving the original information.

##### 3. Operational principle

A publisher establishes conditions determining which items an audience can see. When someone contributes an item satisfying those conditions, it becomes visible to that audience. If circumstances subsequently change and the item no longer satisfies the conditions, it ceases to be visible to that audience while remaining available to other eligible audiences.

##### 4. Application to the nature park

The concept would be instantiated as `FilteredSharing[Spotting, Audience]`.

| Functionality | Application of the concept |
| --- | --- |
| Sharing spottings | Visitors can see spottings recorded within the last 24 hours, subject to regional capacity restrictions. |
| Park management and control center | Management retains access to all spottings, including historical and restricted ones. |
| Visitor overload prevention | Spottings within a region that has reached its vehicle limit become invisible to all visitors. |

**Example scenario**

1. Management establishes a maximum of 10 vehicles in a region.
2. With nine vehicles present, a visitor reports a leopard spotting.
3. The spotting becomes visible to visitors and management.
4. A tenth vehicle enters the region.
5. The spotting disappears from every visitor's map but remains visible to management and available for historical analysis.
6. When a vehicle leaves, the spotting becomes visible again, provided it is still within the 24-hour window.

Step 6 is a proposed design decision, since the requirements do not explicitly specify when sharing should resume.

##### 5. Uses in other applications

| Application | Use of the concept |
| --- | --- |
| **ArcGIS Online** | Provides different audiences with filtered views of the same geographical dataset, including restrictions based on geographical boundaries. [Documentation](https://doc.arcgis.com/en/arcgis-online/manage-data/set-view-definition.htm) |
| **Smartsheet Dynamic View** | Allows users to access selected records according to filtering conditions, such as whether a task is assigned to them. [Smartsheet Learning Center](https://help.smartsheet.com/articles/2478391-dynamic-view-create-administrate-views) |

##### 6. Concept independence

An important aspect of Jackson's theory is that concepts should remain independently understandable and reusable.

`FilteredSharing` therefore has no inherent knowledge of animals, GPS coordinates, vehicles, regions or capacity limits. Other concepts would be responsible for determining vehicle occupancy, recording spottings and maintaining historical data.

Their behaviour would be coordinated through **synchronizations**, preserving the independence of `FilteredSharing` while allowing the application to implement the park-specific sharing rules.
