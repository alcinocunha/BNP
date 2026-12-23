# AI-Assisted Concept Design of a Nature Park App

Supplementary material for the paper by **Alcino Cunha**, accepted for the
[Design & AI Challenge](https://docs.google.com/document/d/1lvGGa7JFay3hMRqEFJXWhHvF7ysLRCOWWJm7QiuYwEE/edit?tab=t.0#heading=h.8ablbek3olsf)
at the [4th International Workshop on Designing Software (Designing 2027)](https://conf.researchr.org/home/icse-2027/designing-2027).

How can visitors share wildlife sightings without drawing more vehicles to
an already crowded area? In the Bainomugisha Nature Park (BNP) app, visitors
see recent sightings on a map. When a region reaches capacity, sightings
there disappear from the visitor map but remain available to the park's
control centre.

We used large language models to apply Daniel Jackson's concept design
methodology to this problem. We studied three tasks separately. We asked
the models to [identify reusable concepts](#1-concept-identification),
[specify their behavior](#2-concept-specification) and
[design and verify the reactions that coordinate them](#3-reaction-specification-and-verification).

[Paper (PDF)](Paper/paper.pdf) · [Case study (PDF)](Case%20Study_%20Nature%20Park%20Wildlife%20App.pdf) · [Design in Figures 3 and 4](Assistant/BNP.md) · [Final BNP design](Combined/BNP.md)

## Repository contents

| Directory | Contents |
| --- | --- |
| [Designer](Designer/) | Manually written concept specifications, user requests and the initial BNP specification |
| [Assistant](Assistant/) | AI-generated concept specifications and Sol's revised BNP design with disjoint regions |
| [Combined](Combined/) | Concept specifications combining the manual and AI-generated versions, revised user requests and the final BNP design supporting overlapping regions |
| [Interactions](Interactions/) | Markdown transcripts of all 64 shared conversations, organized by task and run |
| [Paper](Paper/) | Paper in PDF format, LaTeX source and bibliography |

## Experiments

All conversation links below open [local Markdown transcripts](Interactions/README.md)
that can be read without signing in. Each transcript includes the original
ChatGPT link and identifies any files referenced in the exchange.

We used GPT-6.1 Sol and GPT-6.3 Astra with the *extra high* reasoning setting.
To evaluate each task independently, we prepared our own catalogue and
concept specifications. We used the manual catalogue as input to the
second task and the manual specifications as input to the third.

### 1. Concept identification

We asked each model to identify reusable concepts for sharing sightings,
supporting park management and preventing overcrowding. We ran each of the
two prompting strategies three times per model.

#### One-shot catalogues (Table II)

We requested a complete catalogue in a single prompt. Table II includes
only the core concepts. The linked responses also include any optional
concepts the models suggested.

| Model | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| GPT-6.1 Sol | [Catalogue][sol-one-shot-1] | [Catalogue][sol-one-shot-2] | [Catalogue][sol-one-shot-3] |
| GPT-6.3 Astra | [Catalogue][astra-one-shot-1] | [Catalogue][astra-one-shot-2] | [Catalogue][astra-one-shot-3] |

#### Incremental catalogues (Table III)

We requested one concept at a time. Each step started in a fresh session
with the problem description and the names, parameters and purposes of
the concepts retained so far.

Each run occupies one column. Select a concept to see the interaction in which
the model proposed it. *Sufficient* links to the final interaction, when
the model considered the catalogue sufficient and we decided to stop.
The model sometimes suggested an optional addition at this step.

##### GPT-6.1 Sol

| Step | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| 1 | [GeolocatedReporting][sol-1-1] | [GeolocatedReporting][sol-2-1] | [Geofencing][sol-3-1] |
| 2 | [OccupancyMonitoring][sol-1-2] | [RegionalOccupancy][sol-2-2] | [EventLogging][sol-3-2] |
| 3 | [SelectiveSharing][sol-1-3] | [LocationTracking][sol-2-3] | [Publishing][sol-3-3] |
| 4 | [LocationTracking][sol-1-4] | [SelectiveSharing][sol-2-4] | [ThresholdMonitoring][sol-3-4] |
| 5 | [RegionDefining][sol-1-5] | [Sufficient][sol-2-5] | [LocationTracking][sol-3-5] |
| 6 | [Expiring][sol-1-6] |  | [Expiring][sol-3-6] |
| 7 | [Sufficient][sol-1-7] |  | [MapBrowsing][sol-3-7] |
| 8 |  |  | [Sufficient][sol-3-8] |

##### GPT-6.3 Astra

| Step | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| 1 | [OccupancyMonitoring][astra-1-1] | [SmartCollection][astra-2-1] | [FilteredSharing][astra-3-1] |
| 2 | [ObservationSharing][astra-1-2] | [LocationLogging][astra-2-2] | [OccupancyMonitoring][astra-3-2] |
| 3 | [LocationTracking][astra-1-3] | [OccupancyMonitoring][astra-2-3] | [ObservationLogging][astra-3-3] |
| 4 | [Geofencing][astra-1-4] | [LiveLocationTracking][astra-2-4] | [LocationTracking][astra-3-4] |
| 5 | [SelectivePublishing][astra-1-5] | [SelectiveSharing][astra-2-5] | [Geofencing][astra-3-5] |
| 6 | [HistoryKeeping][astra-1-6] | [Geofencing][astra-2-6] | [MapLayering][astra-3-6] |
| 7 | [RollingWindow][astra-1-7] | [MapLayering][astra-2-7] | [TimeWindowing][astra-3-7] |
| 8 | [MapLayering][astra-1-8] | [Sufficient][astra-2-8] | [Sufficient][astra-3-8] |
| 9 | [Sufficient][astra-1-9] |  |  |

#### Catalogue evaluation (Section V-A)

We presented our manual catalogue (Table I) as **A** and Sol's first
one-shot catalogue (Table II) as **B**. We asked Astra to
[compare the catalogues and justify its preference][compare-catalogues]
without disclosing authorship or prescribing evaluation criteria.
In a [follow-up experiment](#follow-up-experiment-with-overlapping-regions-section-vi),
we explored both alternatives that Astra proposed.

### 2. Concept specification

For each concept in our manual catalogue, we started a fresh session,
gave Sol the concept's name and purpose, and requested a complete
specification without mentioning the BNP app.

For each concept, we then asked Astra to compare the manual specification
(**A**) with Sol's (**B**) without disclosing authorship. We also asked
how the two could be improved or combined. Each row links to all three
specifications and to the generation and evaluation conversations
(Sections IV-B and V-B).

| Concept | Manual (A) | AI-generated (B) | Combined | Generation | Evaluation |
| --- | --- | --- | --- | --- | --- |
| Beaconing | [Spec](Designer/Beaconing.md) | [Spec](Assistant/Beaconing.md) | [Spec](Combined/Beaconing.md) | [Sol][generate-beaconing] | [Astra][compare-beaconing] |
| LiveTracking | [Spec](Designer/LiveTracking.md) | [Spec](Assistant/LiveTracking.md) | [Spec](Combined/LiveTracking.md) | [Sol][generate-livetracking] | [Astra][compare-livetracking] |
| Logging | [Spec](Designer/Logging.md) | [Spec](Assistant/Logging.md) | [Spec](Combined/Logging.md) | [Sol][generate-logging] | [Astra][compare-logging] |
| Thresholding | [Spec](Designer/Thresholding.md) | [Spec](Assistant/Thresholding.md) | [Spec](Combined/Thresholding.md) | [Sol][generate-thresholding] | [Astra][compare-thresholding] |

### 3. Reaction specification and verification

We gave Sol the four **manual** concept specifications, the
[Requesting concept](Designer/Requesting.md) and the
[initial BNP specification](Designer/BNP.md), which defines the concrete
types, concept instances and global safety invariants. We asked Sol to
write the reactions coordinating these concepts.

Sol reported 103,800 successful simulation checks. When we asked which
assumptions needed independent review, Sol pointed out that its simulator
excluded some execution orders allowed by our intended semantics. With
overlapping regions, those orders could prevent an interaction from
finishing or make a sighting visible in an overcrowded region. After
exploring two revisions, we required monitored regions to be disjoint.

- [Reaction design and verification with GPT-6.1 Sol][reactions] (Section V-C)
- [Design with disjoint regions and its 12 reactions](Assistant/BNP.md#reactions) (Figures 3 and 4)
- [Sol's argument for the safety invariants](Assistant/BNP.md#invariant-check)

### Follow-up experiment with overlapping regions (Section VI)

We first tried Astra's five-concept alternative by adding `Geofencing` to
our manual catalogue. We repeated the reaction synthesis experiment with
overlapping regions.

| Concept | Manual (A) | AI-generated (B) | Combined | Generation | Evaluation |
| --- | --- | --- | --- | --- | --- |
| Geofencing | [Spec](Designer/Geofencing.md) | [Spec](Assistant/Geofencing.md) | [Spec](Combined/Geofencing.md) | [Generation chat][generate-geofencing] | [Comparison chat][compare-geofencing] |

Keeping the beacons consistent with regional occupancy was still difficult.
For example, a sighting in two regions should stay hidden if one region
drops below capacity just as the other reaches its limit. Restoring the
beacon in response to the first change alone can expose the sighting.

When comparing the catalogues, Astra had suggested deriving visibility
from the log. We [explored this idea with the assistant][follow-up-reactions]
and adopted Astra's preferred four-concept design. It uses the combined
specifications of [LiveTracking](Combined/LiveTracking.md),
[Geofencing](Combined/Geofencing.md), [Thresholding](Combined/Thresholding.md)
and [Logging](Combined/Logging.md), together with the revised
[Requesting](Combined/Requesting.md) interface.

The [visitor map](Combined/BNP.md#visitor-sightings) shows a sighting exactly
when it was logged less than 24 hours ago and **every** monitored region
containing it is below capacity. This rule defines the view directly,
eliminating the need for `Beaconing` and the reactions that withdraw and
restore beacons.

- [Final BNP design](Combined/BNP.md) and its [13 reactions](Combined/BNP.md#reactions)
- [Argument for invariant preservation and progress](Combined/BNP.md#preservation-and-progress)
- [Bounded validation and its limitations](Combined/BNP.md#bounded-validation)

## Citation

```bibtex
@inproceedings{cunha2027bnp,
  author    = {Cunha, Alcino},
  title     = {{AI}-Assisted Concept Design of a Nature Park App},
  booktitle = {4th International Workshop on Designing Software (Designing 2027)},
  year      = {2027},
  note      = {Accepted for publication}
}
```

[sol-one-shot-1]: Interactions/OneShot/sol-one-shot-1.md
[sol-one-shot-2]: Interactions/OneShot/sol-one-shot-2.md
[sol-one-shot-3]: Interactions/OneShot/sol-one-shot-3.md
[astra-one-shot-1]: Interactions/OneShot/astra-one-shot-1.md
[astra-one-shot-2]: Interactions/OneShot/astra-one-shot-2.md
[astra-one-shot-3]: Interactions/OneShot/astra-one-shot-3.md

[sol-1-1]: Interactions/Incremental/sol-1-1.md
[sol-1-2]: Interactions/Incremental/sol-1-2.md
[sol-1-3]: Interactions/Incremental/sol-1-3.md
[sol-1-4]: Interactions/Incremental/sol-1-4.md
[sol-1-5]: Interactions/Incremental/sol-1-5.md
[sol-1-6]: Interactions/Incremental/sol-1-6.md
[sol-1-7]: Interactions/Incremental/sol-1-7.md
[sol-2-1]: Interactions/Incremental/sol-2-1.md
[sol-2-2]: Interactions/Incremental/sol-2-2.md
[sol-2-3]: Interactions/Incremental/sol-2-3.md
[sol-2-4]: Interactions/Incremental/sol-2-4.md
[sol-2-5]: Interactions/Incremental/sol-2-5.md
[sol-3-1]: Interactions/Incremental/sol-3-1.md
[sol-3-2]: Interactions/Incremental/sol-3-2.md
[sol-3-3]: Interactions/Incremental/sol-3-3.md
[sol-3-4]: Interactions/Incremental/sol-3-4.md
[sol-3-5]: Interactions/Incremental/sol-3-5.md
[sol-3-6]: Interactions/Incremental/sol-3-6.md
[sol-3-7]: Interactions/Incremental/sol-3-7.md
[sol-3-8]: Interactions/Incremental/sol-3-8.md

[astra-1-1]: Interactions/Incremental/astra-1-1.md
[astra-1-2]: Interactions/Incremental/astra-1-2.md
[astra-1-3]: Interactions/Incremental/astra-1-3.md
[astra-1-4]: Interactions/Incremental/astra-1-4.md
[astra-1-5]: Interactions/Incremental/astra-1-5.md
[astra-1-6]: Interactions/Incremental/astra-1-6.md
[astra-1-7]: Interactions/Incremental/astra-1-7.md
[astra-1-8]: Interactions/Incremental/astra-1-8.md
[astra-1-9]: Interactions/Incremental/astra-1-9.md
[astra-2-1]: Interactions/Incremental/astra-2-1.md
[astra-2-2]: Interactions/Incremental/astra-2-2.md
[astra-2-3]: Interactions/Incremental/astra-2-3.md
[astra-2-4]: Interactions/Incremental/astra-2-4.md
[astra-2-5]: Interactions/Incremental/astra-2-5.md
[astra-2-6]: Interactions/Incremental/astra-2-6.md
[astra-2-7]: Interactions/Incremental/astra-2-7.md
[astra-2-8]: Interactions/Incremental/astra-2-8.md
[astra-3-1]: Interactions/Incremental/astra-3-1.md
[astra-3-2]: Interactions/Incremental/astra-3-2.md
[astra-3-3]: Interactions/Incremental/astra-3-3.md
[astra-3-4]: Interactions/Incremental/astra-3-4.md
[astra-3-5]: Interactions/Incremental/astra-3-5.md
[astra-3-6]: Interactions/Incremental/astra-3-6.md
[astra-3-7]: Interactions/Incremental/astra-3-7.md
[astra-3-8]: Interactions/Incremental/astra-3-8.md

[compare-catalogues]: Interactions/Evaluation/compare-catalogues.md
[generate-beaconing]: Interactions/Specification/generate-beaconing.md
[compare-beaconing]: Interactions/Specification/compare-beaconing.md
[generate-livetracking]: Interactions/Specification/generate-livetracking.md
[compare-livetracking]: Interactions/Specification/compare-livetracking.md
[generate-logging]: Interactions/Specification/generate-logging.md
[compare-logging]: Interactions/Specification/compare-logging.md
[generate-thresholding]: Interactions/Specification/generate-thresholding.md
[compare-thresholding]: Interactions/Specification/compare-thresholding.md
[reactions]: Interactions/Reactions/reactions.md

[generate-geofencing]: Interactions/FollowUp/generate-geofencing.md
[compare-geofencing]: Interactions/FollowUp/compare-geofencing.md
[follow-up-reactions]: Interactions/FollowUp/follow-up-reactions.md
