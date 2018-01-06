This page is notes for all the patches, and how to refactor them.


## Experimental Parts Methods

- `AddExperimentalPart`
- `IsExperimentalPart`
- `RemoveExperimentalPart`

These methods can be handled by their own singleton class. It's just bookkeeping.

## Science Value Methods

- `GetNextScienceValue`
- `GetReferenceDataValue`
- `GetScienceValue`
- `CanAfford`

These are the methods to determine how much science an experiment is worth.

### CanAfford

This can be left as-is.

## Experiment IDs

- `GetBiomeTags`
- `GetExperimentIDs`
- `GetMiniBiomedisplayNameByScienceID`
- `GetMiniBiomedisplayNameByUnityTag`
- `GetMiniBiomeTags`
- `GetSituationTags`


These need to be made general and modable, to add situations and biomes that don't physically exist. For now, they can stay as-is.

## Descriptions and Strings

- `GetBiomeTagsLocalized`
- `GetMiniBiomeTagsLocalized`
- `GetResults`
- `GetSituationTagsDescriptions`
- `GetTechnologyTitle`
- `ScienceTransmissionRewardString`

Need to update these as the other methods are changed. It might be worthwhile to re-implement them with the same behavior as the stock versions, so that future changes are much easier.

## Experiments

- `GetExperiment`
- `GetExperimentSubject`
- `GetExperimentSubjectWithSource`

These methods convert ID's into proper objects. A lot of assumptions about how the science system works are built into these methods, so they need to be re-written with more general stuff in mind.

## Science

Surprisingly, all the methods dealing directly with the science point total are either private-static or contained within `ResearchAndDevelopment`, so no cleanup is needed. Good job, KSP team!

## Tech Tree

- `GetTechnologyState`
- `PartModelPurchased`
- `PartTechAvailable`

These methods expose a very powerful API for the tech tree mechanics. It wouldn't take much digging to make a total overhaul of the tech tree possible.

## Contracts

- `ResearchedValidContractObjectivesParametric`
- `ResearchedValidContractObjectives`

Bookkeeping methods for Contracts. Remember to update these when something else changes; it might be worthwhile to re-implement the stock behavior to make changes easier.

## Debugging

- `CheckForMissingParts`
- `CountUniversalScience`
- `PartAssignmentSummary`

These are the lowest-priority patches. Make sure they don't crash the game, but otherwise, ignore until everything else is done.

## Misc

- `RefreshTechTreeUI`

I don't even.
