# Interaction archive

[Paper](../Paper/paper.pdf) · [Experiment guide](../README.md) · [Final BNP design](../Combined/BNP.md)

This archive contains the 64 shared conversations cited in the experiment
guide, captured on 23 December 2026. All 163 visible messages can be read
without a ChatGPT account. Each transcript links to the original shared
conversation, which may require workspace access.

## Concept identification

### One-shot catalogues (Table II)

| Model | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| GPT-6.1 Sol | [Run 1](OneShot/sol-one-shot-1.md) | [Run 2](OneShot/sol-one-shot-2.md) | [Run 3](OneShot/sol-one-shot-3.md) |
| GPT-6.3 Astra | [Run 1](OneShot/astra-one-shot-1.md) | [Run 2](OneShot/astra-one-shot-2.md) | [Run 3](OneShot/astra-one-shot-3.md) |

### Incremental catalogues (Table III)

Each step opens a separate conversation. The final **Sufficient** entry
records the decision to stop. It may also contain optional suggestions.

#### GPT-6.1 Sol

| Step | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| 1 | [GeolocatedReporting](Incremental/sol-1-1.md) | [GeolocatedReporting](Incremental/sol-2-1.md) | [Geofencing](Incremental/sol-3-1.md) |
| 2 | [OccupancyMonitoring](Incremental/sol-1-2.md) | [RegionalOccupancy](Incremental/sol-2-2.md) | [EventLogging](Incremental/sol-3-2.md) |
| 3 | [SelectiveSharing](Incremental/sol-1-3.md) | [LocationTracking](Incremental/sol-2-3.md) | [Publishing](Incremental/sol-3-3.md) |
| 4 | [LocationTracking](Incremental/sol-1-4.md) | [SelectiveSharing](Incremental/sol-2-4.md) | [ThresholdMonitoring](Incremental/sol-3-4.md) |
| 5 | [RegionDefining](Incremental/sol-1-5.md) | [Sufficient](Incremental/sol-2-5.md) | [LocationTracking](Incremental/sol-3-5.md) |
| 6 | [Expiring](Incremental/sol-1-6.md) |  | [Expiring](Incremental/sol-3-6.md) |
| 7 | [Sufficient](Incremental/sol-1-7.md) |  | [MapBrowsing](Incremental/sol-3-7.md) |
| 8 |  |  | [Sufficient](Incremental/sol-3-8.md) |

#### GPT-6.3 Astra

| Step | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| 1 | [OccupancyMonitoring](Incremental/astra-1-1.md) | [SmartCollection](Incremental/astra-2-1.md) | [FilteredSharing](Incremental/astra-3-1.md) |
| 2 | [ObservationSharing](Incremental/astra-1-2.md) | [LocationLogging](Incremental/astra-2-2.md) | [OccupancyMonitoring](Incremental/astra-3-2.md) |
| 3 | [LocationTracking](Incremental/astra-1-3.md) | [OccupancyMonitoring](Incremental/astra-2-3.md) | [ObservationLogging](Incremental/astra-3-3.md) |
| 4 | [Geofencing](Incremental/astra-1-4.md) | [LiveLocationTracking](Incremental/astra-2-4.md) | [LocationTracking](Incremental/astra-3-4.md) |
| 5 | [SelectivePublishing](Incremental/astra-1-5.md) | [SelectiveSharing](Incremental/astra-2-5.md) | [Geofencing](Incremental/astra-3-5.md) |
| 6 | [HistoryKeeping](Incremental/astra-1-6.md) | [Geofencing](Incremental/astra-2-6.md) | [MapLayering](Incremental/astra-3-6.md) |
| 7 | [RollingWindow](Incremental/astra-1-7.md) | [MapLayering](Incremental/astra-2-7.md) | [TimeWindowing](Incremental/astra-3-7.md) |
| 8 | [MapLayering](Incremental/astra-1-8.md) | [Sufficient](Incremental/astra-2-8.md) | [Sufficient](Incremental/astra-3-8.md) |
| 9 | [Sufficient](Incremental/astra-1-9.md) |  |  |

### Catalogue evaluation (Section V-A)

[Astra compares the manual catalogue with Sol’s first one-shot catalogue](Evaluation/compare-catalogues.md)
and sketches two alternatives, including a visitor map derived from the log.

## Concept specification (Sections IV-B and V-B)

| Concept | GPT-6.1 Sol | GPT-6.3 Astra |
| --- | --- | --- |
| Beaconing | [Specification](Specification/generate-beaconing.md) | [Comparison and revision](Specification/compare-beaconing.md) |
| LiveTracking | [Specification](Specification/generate-livetracking.md) | [Comparison and revision](Specification/compare-livetracking.md) |
| Logging | [Specification](Specification/generate-logging.md) | [Comparison and revision](Specification/compare-logging.md) |
| Thresholding | [Specification](Specification/generate-thresholding.md) | [Comparison and revision](Specification/compare-thresholding.md) |

## Reaction specification and verification (Sections IV-C and V-C)

[Sol’s reaction design and verification discussion](Reactions/reactions.md)
covers the simulation assumptions, counterexamples and the decision to
require disjoint regions. See the [revised design](../Assistant/BNP.md)
for the 12 reactions discussed in the paper.

## Follow-up experiment (Section VI)

1. [Geofencing specification](FollowUp/generate-geofencing.md)
2. [Comparison and revision of the Geofencing specifications](FollowUp/compare-geofencing.md)
3. [Overlapping regions and the visitor map](FollowUp/follow-up-reactions.md)

The third link starts partway through the discussion. It includes the
decision to replace `Beaconing` with a view and the link to the
[final design](../Combined/BNP.md).

## Reading the transcripts

- The transcripts follow the shared messages in order, including visible
  assistant progress updates. They preserve the original wording, including
  typos. Headings, links, tables, formulas and code were converted to
  Markdown. Mermaid diagrams use the source displayed in the chat.
- Model labels follow the experiment records. The three follow-up
  transcripts omit model labels because the shared pages did not identify them.
- Links in the text preserve visible citation targets. A label such as
  “+2” indicates additional sources grouped by ChatGPT. Expandable source
  lists are outside the transcript. Tracking and session parameters were
  removed from citation links.
- File references point to repository copies where available. Astra’s
  one-shot replies include the catalogue text, but the separate Word and
  PDF downloads are not part of this archive.
