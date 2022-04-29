# ntLink Gap-filling Feature
The ntLink `gap_fill` feature was introduced in ntLink v1.2.0, and provides functionality for filling ntLink-induced scaffold gaps with read sequence.

## Background
Most scaffolders will introduce ambiguous sequence (`N`s) between joined sequences. If left unfilled, these regions of the assembled genome remain unknown and can interfere with various downstream analyses such as gene annotation. 

## ntLink gap-filling algorithm
![](https://www.bcgsc.ca/downloads/btl/ntLink/ntLink_gap_filling.png)

## How to use the gap-filling feature
This mode is enabled by adding the `gap_fill` target to the ntLink command. `overlap=True` is required when using the gap-filling feature.
Note that the gaps will be filled with raw read sequence, so subsequent polishing is a good idea.