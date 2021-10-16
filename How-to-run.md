* [Quick version for the impatient](#quick-version-(for-the-impatient))
* [Input files](#input-files)
* [Standard output](#standard-output)
    * [Basic](#basic)
    * [Verbose](#verbose)
* [Output files](#output-files)
    * [Summary table](#summary-table)
    * [JSON](#json)
    * [Locus matching sequences](#locus-matching-sequences)


## Quick version (for the impatient)

Kaptive needs the following input files to run (included in this repository):
* A multi-record Genbank file with your known loci (nucleotide sequences for each whole locus and protein sequences for their genes)
* One or more assemblies in FASTA format

Example command:

`kaptive.py -a path/to/assemblies/*.fasta -k database.gbk -o output_directory/prefix`

For each input assembly file, Kaptive will identify the closest known locus type and report information about the corresponding locus genes.

It generates the following output files:
* A FASTA file for each input assembly with the nucleotide sequences matching the closest locus
* A table summarising the results for all input assemblies

Character codes in the output indicate problems with the locus match:
* `?` = the match was not in a single piece, possible due to a poor match or discontiguous assembly.
* `-` = genes expected in the locus were not found.
* `+` = extra genes were found in the locus.
* `*` = one or more expected genes was found but with low identity.

## Input files

#### Assemblies

Using the `-a` (or `--assembly`) argument, you must provide one or more FASTA files to analyse. There are no particular requirements about the header formats in these inputs.

#### Locus references

Using the `-k` (or `--k_refs`) argument, you must provide a Genbank file containing one record for each known locus.

This input Genbank has the following requirements:
* The `source` feature must contain a `note` qualifier which begins with a label such as 'K locus:'. Whatever follows is used as the locus name. The label is automatically determined, and any consistent label ending in a colon will work. However, the user can specify exactly which label to use with `--locus_label`, if desired.
* Any locus gene should be annotated as `CDS` features. All `CDS` features will be used and any other type of feature will be ignored.
* If the gene has a name, it should be specified in a `gene` qualifier. This is not required, but if absent the gene will only be named using its numbered position in the locus.

Example piece of input Genbank file:
```
source          1..23877
                /organism="Klebsiella pneumoniae"
                /mol_type="genomic DNA"
                /note="K locus: K1"
CDS             1..897
                /gene="galF"
```

#### Allelic typing

You can also supply Kaptive with a FASTA file of gene alleles using the `-g` (or `--allelic_typing`) 
argument. For example, `wzi_wzc_db.fasta` (included with Kaptive) contains wzi and wzc alleles. This file must be formatted as an [SRST2](https://github.com/katholt/srst2) database with integers for allele names.

If used, Kaptive will report the number of the best allele for each type gene within the found locus. If there is no perfect match, Kaptive reports the best match and adds a `*` to the allele number. To be clear, Kaptive will only search for the genes in the locus sequence, not in the entire genome (check out [this tool](https://github.com/rrwick/SRST2-table-from-assemblies) if an entire-genome search is needed).


## Standard output

#### Basic

Kaptive will write a simple line to stdout for each assembly:
* the assembly name
* the best locus match
* character codes for any match problems

Example (no type genes supplied):
```
assembly_1: K2*
assembly_2: K4
assembly_3: KL17?-*
```

Example (with type genes):
```
assembly_1: K2*, wzc=2, wzi=2
assembly_2: K4, wzc=1, wzi=127
assembly_3: KL17?-*, wzc=18*, wzi=137*
```

#### Verbose

If run without the `-v` or `--verbose` option, Kaptive will give detailed information about each assembly including:
* Which locus reference best matched the assembly
* Information about the nucleotide sequence match between the assembly and the best locus reference:
  * % Coverage and % identity
  * Length discrepancy (only available if assembled locus match is in one piece)
  * Contig names and coordinates for matching sequences
* Details about found genes:
  * Whether they were expected or unexpected
  * Whether they were found inside or outside the locus matching sequence
  * % Coverage and % identity
  * Contig names and coordinates for matching sequences
* Best alleles for each type gene (if the user supplied a type gene database)


## Output files

#### Summary table

Kaptive produces a single tab-delimited table summarising the results of all input assemblies. It has the following columns:
* **Assembly**: the name of the input assembly, taken from the assembly filename.
* **Best match locus**: the locus type which most closely matches the assembly, based on BLAST coverage.
* **Match confidence**: a categorical measure of match quality:
  * `Perfect` = the locus was found in a single piece with 100% coverage and 100% identity.
  * `Very high` = the locus was found in a single piece with ≥99% coverage and ≥95% identity, with no missing genes and no extra genes.
  * `High` = the locus was found in a single piece with ≥99% coverage, with ≤ 3 missing genes and no extra genes.
  * `Good` = the locus was found in a single piece or with ≥95% coverage, with ≤ 3 missing genes and ≤ 1 extra genes.
  * `Low` = the locus was found in a single piece or with ≥90% coverage, with ≤ 3 missing genes and ≤ 2 extra genes.
  * `None` = did not qualify for any of the above.
* **Problems**: characters indicating issues with the locus match. An absence of any such characters indicates a very good match.
  * `?` = the match was not in a single piece, possible due to a poor match or discontiguous assembly.
  * `-` = genes expected in the locus were not found.
  * `+` = extra genes were found in the locus.
  * `*` = one or more expected genes was found but with low identity.
* **Coverage**: the percent of the locus reference which BLAST found in the assembly.
* **Identity**: the nucleotide identity of the BLAST hits between locus reference and assembly.
* **Length discrepancy**: the difference in length between the locus match and the corresponding part of the assembly. Only available if the locus was found in a single piece (i.e. the `?` problem character is not used).
* **Expected genes in locus**: a fraction indicating how many of the genes in the best matching locus were found in the locus part of the assembly.
* **Expected genes in locus, details**: gene names and percent identity (from the BLAST hits) for the expected genes found in the locus part of the assembly.
* **Missing expected genes**: a string listing the gene names of expected genes that were not found.
* **Other genes in locus**: the number of unexpected genes (genes from loci other than the best match) which were found in the locus part of the assembly.
* **Other genes in locus, details**: gene names and percent identity (from the BLAST hits) for the other genes found in the locus part of the assembly.
* **Expected genes outside locus**: the number of expected genes which were found in the assembly but not in the locus part of the assembly (usually zero)
* **Expected genes outside locus, details**: gene names and percent identity (from the BLAST hits) for the expected genes found outside the locus part of the assembly.
* **Other genes outside locus**: the number of unexpected genes (genes from loci other than the best match) which were found outside the locus part of the assembly.
* **Other genes outside locus, details**: gene names and percent identity (from the BLAST hits) for the other genes found outside the locus part of the assembly.
* One column for each type gene (if the user supplied a type gene database)

If the summary table already exists, Kaptive will append to it (not overwrite it). This allows you to run Kaptive in parallel on many assemblies, all outputting to the same table file.

To disable the table file output, run Kaptive with `--no_table`.


#### JSON

Kaptive also outputs its results in a JSON file which contains all information from the above table, as well as more detail about BLAST results and reference sequences.

To disable JSON output, run Kaptive with `--no_json`.


#### Locus matching sequences

For each input assembly, Kaptive produces a fasta file of the region(s) of the assembly which correspond to the best locus match. This may be a single piece (in cases of a good assembly and a strong match) or it may be in multiple pieces (in cases of poor assembly and/or a novel locus). The file is named using the output prefix and the assembly name.

To these output files, run Kaptive with `--no_seq_out`.