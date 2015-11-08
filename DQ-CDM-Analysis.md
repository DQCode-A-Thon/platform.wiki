# DQ CDM Problem Analysis

This is a powerful model but the data transformations make the different data sources mostly incompatible. Only the Achilles data is imported with sufficient fidelity in the metadata for generalized tools to take advantage of the DQCDM.

## Measures
* Measures are named inconsistently. For example, MS and PCORnet name their measures by an aggregate of the dimension sets and some other metadata, whereas PHIS names their measures by research questions. In PCORnet, it is possible in general to aggregate measures with the same dimension sets (because measure names are virtually meaningless), whereas in PHIS the measure name is a 'prime stratification' that takes precedence over other stratifiers.
* Measure ids are duplicated across datasets - so the datasets can't be merged.

## Dimensions
* Not all relevant dimensions are included in the data, some are only captured in the measure name. For example, the Achilles data sets contain additional stratifications in the measure name.
* Metadata regarding type of data need to be included - can the measure be aggregated? Is it a time series or a categorical variable?
* Time formats are inconsistent
* Sometimes the dim_name provides categorical information, sometimes the dim_value provides the categorical information (phis does this - there is only one dimension set).
* It is awkward to have a fixed number of dimensions in the dimension set table. Why not take advantage of the star schema design and make it unlimited?
* There are implicit hierarchies that aren't captured in a structured way - MS and PCORnet use underscore as a measure name; Achilles uses measure id number for categorization. Because dimensions are the most powerful way of 'slicing' data in DQCDM, consider structuring this data into the dimension sets.

## General
* Naming conventions are not consistent (this was discussed at lunch on Saturday).
* The schema is cumbersome for analysis but good for aggregation and merging. A general export into a visualizable format (wide, denormalized) is needed.