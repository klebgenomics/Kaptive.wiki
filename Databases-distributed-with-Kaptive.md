Kaptive is distributed with databases for detection of _Klebsiella pneumoniae_ species complex and _Acinetobacter baumanii_ surface antigen synthesis loci in the [reference_database](https://github.com/katholt/Kaptive/tree/master/reference_database) directory, (see details below). You can also generate your own databases for use with Kaptive by following these guidelines. 

The existing databases were developed and curated by [Kelly Wyres](https://holtlab.net/kelly-wyres/) (_Klebsiella_) and [Johanna Kenyon](https://research.qut.edu.au/infectionandimmunity/projects/bacterial-polysaccharide-research/) (_A. baumannii_).

We are always keen to expand the utility of Kaptive for the research community, so if you have created a database that you feel will be useful for others and you are willing to share this resource, please get in touch via the [issues page](https://github.com/katholt/Kaptive/issues) or [email](mailto:kaptive.typing@gmail.com). Similarly, if you have identified new locus variants not currently in the existing databases, please let us know!

* [_Klebsiella_ K locus databases](#klebsiella-k-locus-databases)
* [_Klebsiella_ O locus database](#klebsiella-o-locus-database)
* [_Acinetobacter baumannii_ K and OC locus databases](#acinetobacter-baumanii-k-and-oc-locus-databases)

## _Klebsiella_ K locus databases

The _Klebsiella_ K locus primary reference database (`Klebsiella_k_locus_primary_reference.gbk`) comprises full-length (_galF_ to _ugd_) annotated sequences for each distinct _Klebsiella_ K locus, where available:
* KL1 - KL77 correspond to the loci associated with each of the 77 serologically defined K-type references, for which the corresponding predicted serotypes are K1-K77, respectively.
* KL101 and above are defined from DNA sequence data on the basis of gene content, and are not currently associated with any defined serotypes.

Note that insertion sequences (IS) are excluded from this database since we assume that the ancestral sequence was likely IS-free and IS transposase genes are not specific to the K locus.
Synthetic IS-free K locus sequences were generated for K loci for which no naturally occurring IS-free variants have been identified to date.

The variants database (`Klebsiella_k_locus_variant_reference.gbk`) comprises full-length annotated sequences for variants of the distinct loci:
* IS variants are named as KLN -1, -2 etc e.g. KL15-1 is an IS variant of KL15.
* Deletion variants are named KLN-D1, -D2 etc e.g. KL15-D1 is a deletion variant of KL15.
Note that KL156-D1 is included in the primary reference database since no full-length version of this locus has been identified to date. 

We recommend screening your data with the primary reference database first to find the best-matching K locus. If you have poor matches or are particularly interested in detecting variant loci you should try the variant database.  
WARNING: If you use the variant database please inspect your results carefully and decide for yourself what constitutes a confident match! Kaptive is not optimised for accurate variant detection. 

Database versions:
* Kaptive releases v0.5.1 and below include the original _Klebsiella_ K locus databases, as described in [Wyres, K. et al. Microbial Genomics (2016).](http://mgen.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000102)
* Kaptive v0.6.0 and above include four novel primary _Klebsiella_ K locus references defined on the basis of gene content (KL162-KL165) in this [paper](https://www.biorxiv.org/content/10.1101/557785v1).
* Kaptive v0.7.1 and above contain updated versions of the KL53 and KL126 loci (see table below for details). The updated KL126 locus sequence is described in [McDougall, F. et al. Research in Microbiology 2021](https://pubmed.ncbi.nlm.nih.gov/34506927/).
* Kaptive v0.7.2 and above include a novel primary _Klebsiella_ K locus reference defined on the basis of gene content (KL166), which will be described in Li, M. et al. 2021. Characterization of clinically isolated hypermucoviscous _Klebsiella pneumoniae_ in Japan. _In prep._
* Kaptive v0.7.3 and above include four novel primary _Klebsiella_ K locus references defined on the basis of gene content (KL167-KL170), which will be described in Gorrie, C. et al. 2021. Opportunity and diversity: A year of _Klebsiella pneumoniae_ infections in hospital. _In prep._
* Kaptive v2.0 and above (COMING SOON) include 16 novel primary _Klebsiella_ K locus references defined on the basis of gene content (KL171-KL186) and described in Lam, M.M.C et al. 2021. Kaptive 2.0: updated capsule and LPS locus typing for the _Klebsiella pneumoniae_ species complex. _In prep._

Changes to the _Klebsiella_ K locus primary reference database:

| Locus  | Change | Reason | Date of change | Kaptive version no. |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| KL53  | Annotation update: _wcaJ_ changed to _wbaP_ | Error in original annotation | 21 July 2020 | v 0.7.1 | 
| KL126  | Sequence update: new sequence from isolate FF923 includes _rmlBADC_ genes between _gnd_ and _ugd_ | Assembly scaffolding error in original sequence from isolate A-003-I-a-1 | 21 July 2020 | v 0.7.1 |

## _Klebsiella_ O locus database

The _Klebsiella_ O locus database (`Klebsiella_o_locus_primary_reference.gbk`) contains annotated sequences for 13 distinct _Klebsiella_ O loci.

O locus classification requires some special logic, as the O1 and O2 serotypes are associated with the same loci and the distinction between O1 and each of the four defined O2 subtypes (O2a, O2afg, O2ac, O2aeh) is determined by the presence/absence of 'extra genes' elsewhere in the chromosome as indicated in the table below. Kaptive therefore looks for these genes to predict antigen (sub)types. (Note that the original implementation of O locus typing in Kaptive (< v2.0) distinguished O1 and O2 but not the O2 subtypes.)

Read more about the O locus and its classification here: [The diversity of _Klebsiella_ pneumoniae surface polysaccharides](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5320592/).

Find out about the genetic determinants of O1 and O2 (sub)types here: [Molecular basis for the structural diversity in serogroup O2-antigen polysaccharides in _Klebsiella pneumoniae_](https://pubmed.ncbi.nlm.nih.gov/29602878/).

Database versions:
* Kaptive v0.4.0 and above include the original version of the _Klebsiella_ O locus database, as described in [Wick, R. et al. J Clin Microbiol (2019).](http://jcm.asm.org/content/56/6/e00197-18)
* Kaptive v2.0 (COMING SOON) and above include a novel O locus reference (O1/O2v3) and updated 'Extra genes' for prediction of O1 and O2 antigen (sub)types, as shown in the table below and described in Lam, M.M.C et al. 2021. Kaptive 2.0: updated capsule and LPS locus typing for the _Klebsiella pneumoniae_ species complex. _In prep._

Genetic determinants of O1 and O2 outer LPS antigens as reported in Kaptive:

| **O locus**           | **Extra genes**       | **Kaptive <v2.0**    | **Kaptive ≥v2.0** |
| --------------------- | --------------------- | -------------------- | ----------------- |
| **Locus<sup>a</sup>** | **Locus<sup>a</sup>** | **Type<sup>b</sup>** |
| O1/O2v1               | none                  | O2v1                 | O1/O2v1           | O2a |
| O1/O2v2               | none                  | O2v2                 | O1/O2v2           | O2afg |
| O1/O2v3               | none                  | Na                   | O1/O2v3           | O2a |
| O1/O2v1               | _wbbYZ<sup>c</sup>_   | O1v1                 | O1/O2v1           | O1 |
| O1/O2v2               | _wbbYZ<sup>c</sup>_   | O1v2                 | O1/O2v2           | O1 |
| O1/O2v3               | _wbbYZ<sup>c</sup>_   | Na                   | O1/O2v3           | O1 |
| O1/O2v1               | _wbbY_ OR _wbbZ_      | O1/O2v1              | Na                | Na |
| O1/O2v2               | _wbbY_ OR _wbbZ_      | O1/O2v2              | Na                | Na |
| O1/O2v3               | _wbbY_ OR _wbbZ_      | Na                   | Na                | Na |
| O1/O2v1               | _wbmVW_               | Na                   | O1/O2v1           | O2ac |
| O1/O2v2               | _wbmVW_               | Na                   | O1/O2v2           | O2ac |
| O1/O2v3               | _wbmVW_               | Na                   | O1/O2v3           | O2ac |
| O1/O2v1               | _gmlABD_              | Na                   | O1/O2v1           | O2aeh |
| O1/O2v2               | _gmlABD_              | Na                   | O1/O2v2           | O2aeh |
| O1/O2v3               | _gmlABD_              | Na                   | O1/O2v3           | O2aeh |
| O1/O2v1               | _wbbY_ AND _wbmVW_    | Na                   | O1/O2v1           | O1 (O2ac)<sup>d</sup> |
| O1/O2v2               | _wbbY_ AND _wbmVW_    | Na                   | O1/O2v2           | O1 (O2ac)<sup>d</sup> |
| O1/O2v3               | _wbbY_ AND _wbmVW_    | Na                   | O1/O2v3           | O1 (O2ac)<sup>d</sup> |

<sup>a</sup> as reported in the ‘Best match locus’ column in the Kaptive output
<sup>b</sup> predicted antigenic serotype reported in the ‘Best match type’ column in the Kaptive output (v2.0 and above)
<sup>c</sup> Kaptive v2.0 and above check only for wbbY. 
Na- not applicable

## _Acinetobacter baunannii_ K and OC locus databases

The _A. baumannii_ K (capsule) locus reference database (`Acinetobacter_baumannii_k_locus_primary_reference.gbk`) contains annotated sequences for 92 distinct K loci.
The _A. baumannii_ OC (lipooligosaccharide outer core) locus reference database (`Acinetobacter_baumannii_OC_locus_primary_reference.gbk`) contains annotated sequences for 12 distinct OC loci.

WARNING: These databases have been developed and tested specifically for _A. baumannii_ and may not be suitable for screening other _Acinetobacter_ species. You can check that your assembly is a true _A. baumannii_ by screening for the _oxaAB_ gene e.g. using blastn.

 Database versions:
* Kaptive v0.7.0 and above include the original _A. baumannii_ K and OC locus databases, as described in [Wyres, KL. et al. Microbial Genomics, 2020.](https://doi.org/10.1099/mgen.0.000339)