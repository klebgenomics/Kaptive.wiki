Kaptive will indicate the best matching locus and types, and its confidence in the match:

* **Perfect** = the locus was found in a single piece with 100% coverage and 100% identity to the reference.
* **Very high** = the locus was found in a single piece with ≥99% coverage and ≥95% identity, with no missing genes and no extra genes.
* **High** = the locus was found in a single piece with ≥99% coverage, with ≤ 3 missing genes and no extra genes.
* **Good** = the locus was found in a single piece or with ≥95% coverage, with ≤ 3 missing genes and ≤ 1 extra genes.
* **Low** = the locus was found in a single piece or with ≥90% coverage, with ≤ 3 missing genes and ≤ 2 extra genes.
* **None** = did not qualify for any of the above.

We encourage users to make their own decisions about the confidence levels they are happy to accept for their specific analyses, but at a minimum **we recommend excluding matches with 'Low' or 'None' confidence** unless additional manual investigations are made. Inspection of the additional columns in the output table can give some indications of the causes of low confidence matches, but further exploration using BLASTn comparisons and visualisations are often required e.g. using Bandage assembly graph viewer or the Artemis Comparison Tool.

Below are some examples of Kaptive results and suggested interpretations. The gene details columns of the table have been excluded for brevity, as they can be quite long.

## 'Perfect' and 'Very high' confidence matches

#### Example 1

Assembly | Best match locus | Best match type | Confidence | Problems | Coverage | Identity | Length discrepancy | Expected genes in locus | Expected genes in locus, details | Missing expected genes | Other genes in locus | Other genes in locus, details | Expected genes outside locus | Expected genes outside locus, details | Other genes outside locus | Other genes outside locus, details
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
assembly_1 | KL1 | K1 | Perfect | | 100% | 100% | 0 bp | 20 / 20 (100%) | ... |  | 0 |  | 0 |  | 2 | ...

This is a case where our assembly perfectly matches a known K locus, KL1. There are no characters in the 'Problems' column, the coverage and identity are both 100%, with no length discrepancy. A couple of other low-identity K locus genes hits were elsewhere in the assembly, but that's not abnormal and no cause for concern. The KL1 locus is known to encode the K1 serotype, as indicated in the 'Best match type' column.

#### Example 2

Assembly | Best match locus | Best match type | Confidence | Problems | Coverage | Identity | Length discrepancy | Expected genes in locus | Expected genes in locus, details | Missing expected genes | Other genes in locus | Other genes in locus, details | Expected genes outside locus | Expected genes outside locus, details | Other genes outside locus | Other genes outside locus, details
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
assembly_1 | KL1 | K1 | Very high | | 99.94% | 99.81% | -22 bp | 20 / 20 (100%) | ... |  | 0 |  | 0 |  | 2 | ...

This is a case where our assembly very closely matches a known K locus, KL1. There are no characters in the 'Problems' column, the coverage and identity are both high (although not 100%), the length discrepancy is low, and all expected genes were found with high identity. A couple of other low-identity K locus genes hits were elsewhere in the assembly, but that's not abnormal and no cause for concern.

Overall, this is a nice, solid match for the KL1 locus, which is known to encode the K1 serotype, as indicated in the 'Best match type' column.

#### Example 3

Assembly | Best match locus | Best match type | Confidence | Problems | Coverage | Identity | Length discrepancy | Expected genes in locus | Expected genes in locus, details | Missing expected genes | Other genes in locus | Other genes in locus, details | Expected genes outside locus | Expected genes outside locus, details | Other genes outside locus | Other genes outside locus, details
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
assembly_2 | KL102 | unknown | Very high | * | 99.84% | 95.32% | +97 bp | 19 / 19 (100%) | ... |  | 0 |  | 0 |  | 2 | ...

This case shows an assembly that matches the KL102 locus sequence (encoding an unknown serotype), but not as closely as our previous examples. The `*` character indicates that one or more of the expected genes falls below the identity threshold (default 95%). The 'Expected genes in K locus, details' columns, excluded here for brevity, would show the identity for each gene.

Our sample still almost certainly has a K locus of KL102, but it has diverged a bit more from the reference, possibly due to mutation and/or recombination. 

## 'High' and 'Good' matches

#### Example 4


Assembly | Best match locus | Best match type | Confidence | Problems | Coverage | Identity | Length discrepancy | Expected genes in locus | Expected genes in locus, details | Missing expected genes | Other genes in locus | Other genes in locus, details | Expected genes outside locus | Expected genes outside locus, details | Other genes outside locus | Other genes outside locus, details
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
assembly_3 | KL2 | K2 | Good | ?- | 99.95% | 98.38% | n/a | 17 / 18 (94.4%) | ... | K2-CDS17-manB | 0 |  | 0 |  | 1 | ...

Here is a case where our assembly matched a known K locus well (high coverage and identity) but with a couple of problems. First, the `?` character indicates that the K locus sequence was not found in one piece in the assembly. Second, one of the expected genes (K2-CDS17-manB) was not found in the gene BLAST search.

In cases like this, it may be worth examining the case in more detail outside of Kaptive. For this example, such an examination may have revealed that the assembly was poor (broken into many small pieces) and the _manB_ gene happened to be split between two contigs. So the _manB_ gene isn't really missing, it's just broken in two. Our sample most likely is a very good match for KL2, but the poor assembly quality made it difficult for Kaptive to determine that automatically.

Alternatively, this example may represent an insertion sequence variant of the KL2 locus. In this case the insertion sequence (a mobile genetic element) has inserted within K2-CDS17-manB causing a gene interruption. Since the insertion sequence is also repeated elsewhere in the genome it has also resulted in assembly fragmentation. Depending on your specific analysis question, you may be happy to simply assign this assembly as a match to KL2 (e.g. if your question is around K locus epidemiology), or you may wish to distinguish it is an insertion sequence variant (e.g. if your goal is to predict serotypes, for which the impact of such an insertion is likely unknown). 

#### Poor match

Assembly | Best match locus | Problems | Coverage | Identity | Length discrepancy | Expected genes in locus | Expected genes in locus, details | Missing expected genes | Other genes in locus | Other genes in locus, details | Expected genes outside locus | Expected genes outside locus, details | Other genes outside locus | Other genes outside locus, details
:---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
assembly_4 | K3 | ?-* | 77.94% | 83.60% | n/a | 15 / 20 (75%) | ... | ... | 0 |  | 0 |  | 5 | ...

In this case, Kaptive did not find a close match to any known K locus sequence. The best match was to K3, but BLAST only found alignments for 78% of the K3 sequence, and only at 84% nucleotide identity. Five of the twenty K3 genes were not found, and the 15 which were found had low identity. The assembly sequences matching K3 did not come in one piece (indicated by `?`), possibly due to assembly problems, but more likely due to the fact that our sample is not in fact K3 but rather has some novel K locus that was not in our reference inputs.

A case such as this demands a closer examination outside of Kaptive. It is likely a novel K locus type, and you may wish to extract and annotate the K locus sequence from the assembly.