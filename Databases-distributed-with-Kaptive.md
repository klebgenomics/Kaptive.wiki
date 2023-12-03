Kaptive is distributed with databases for detection of _Klebsiella pneumoniae_ species complex and _Acinetobacter baumanii_ surface antigen synthesis loci in the [reference_database](https://github.com/katholt/Kaptive/tree/master/reference_database) directory, (see details below). You can also generate your own databases for use with Kaptive by following these guidelines. 

The existing databases were developed and curated by [Kelly Wyres](https://holtlab.net/kelly-wyres/) (_Klebsiella_) and [Johanna Kenyon](https://research.qut.edu.au/infectionandimmunity/projects/bacterial-polysaccharide-research/) (_A. baumannii_).

* [_Klebsiella_ K locus databases](#klebsiella-k-locus-databases)
* [_Klebsiella_ O locus database](#klebsiella-o-locus-database)
* [_Acinetobacter baumannii_ K and OC locus databases](https://github.com/katholt/Kaptive/wiki/Databases-distributed-with-Kaptive#acinetobacter-baunannii-k-and-oc-locus-databases)

A third-party Kaptive database is available for _Vibrio parahaemolyticus_ K and O loci [here](https://github.com/aldertzomer/vibrio_parahaemolyticus_genomoserotyping), created by Aldert Zomer and team (see [preprint](https://doi.org/10.1101/2021.07.06.451262)). The database can be downloaded [here](https://github.com/aldertzomer/vibrio_parahaemolyticus_genomoserotyping) and used as input to command-line Kaptive, it is also available in the online tool [Kaptive-Web](https://kaptive-web.erc.monash.edu/) along with our _Klebsiella_ and _A. baumannii_ databases.

We are always keen to expand the utility of Kaptive for the research community, so if you have created a database that you feel will be useful for others and you are willing to share this resource, please get in touch via the [issues page](https://github.com/katholt/Kaptive/issues) or [email](mailto:kaptive.typing@gmail.com). Similarly, if you have identified new locus variants not currently in the existing databases, please let us know!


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
* Kaptive releases v0.5.1 and below include the original _Klebsiella_ K locus databases, as described in [Wyres, K. et al. Microbial Genomics 2016.](http://mgen.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000102)
* Kaptive v0.6.0 and above include four novel primary _Klebsiella_ K locus references defined on the basis of gene content (KL162-KL165) in [Wyres et al. Genome Medicine 2020](https://pubmed.ncbi.nlm.nih.gov/31948471/).
* Kaptive v0.7.1 and above contain updated versions of the KL53 and KL126 loci (see table below for details). The updated KL126 locus sequence is described in [McDougall, F. et al. Research in Microbiology 2021](https://pubmed.ncbi.nlm.nih.gov/34506927/).
* Kaptive v0.7.2 and above include a novel primary _Klebsiella_ K locus reference defined on the basis of gene content (KL166), described in [Le, MN. et al. Microbial Genomics 2022](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000827).
* Kaptive v0.7.3 and above include four novel primary _Klebsiella_ K locus references defined on the basis of gene content (KL167-KL170), described in [Gorrie, C. et al. Nature Communications 2022.](https://www.nature.com/articles/s41467-022-30717-6)
* Kaptive v2.0 and above include 16 novel primary _Klebsiella_ K locus references defined on the basis of gene content (KL171-KL186) and described in [Lam, M.M.C et al. Microbial Genomics 2022.](https://doi.org/10.1099/mgen.0.000800)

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

Find out about the O1 glycoforms and their genetic determinants here: [Identification of a second glycoform of the clinically prevalent O1 antigen from _Klebsiella pneumoniae_.](https://doi.org/10.1073/pnas.2301302120)

Database versions:
* Kaptive v0.4.0 and above include the original version of the _Klebsiella_ O locus database, as described in [Wick, R. et al. J Clin Microbiol 2019](http://jcm.asm.org/content/56/6/e00197-18).
* Kaptive v2.0 and above include a novel O locus reference (O1/O2v3) and updated 'Extra genes' for prediction of O1 and O2 antigen (sub)types, as shown in the table below and described in [Lam, M.M.C et al. 2021. Microbial Genomics 2022.](https://doi.org/10.1099/mgen.0.000800)
* Kaptive v2.0.8 and above include;   
  i) updated 'Extra genes' logic for prediction of O1 glycoforms, reported as O1a (isolate predicted to produce O1a only) and O1ab (isolate predicted to be able to produce both O1a and O1b glycoforms);   
  ii) OL101 re-assigned as OL13 and its associated phenotype prediction updated to O13, to reflect the [description of the novel O13 polysaccharide structure](https://www.sciencedirect.com/science/article/pii/S0144861723010469). 

Genetic determinants of O1 and O2 outer LPS antigens as reported in Kaptive:
| O locus | Extra genes         | Kaptive < v2.0 (locus<sup>a</sup>)   | Kaptive v2.0+ (locus<sup>a</sup>) | Kaptive v2.0 - v2.0.7 (type<sup>b</sup>)                   | Kaptive v2.0.8+ (type<sup>b</sup>)|
| ------- | ------------------- | ------- | ------- | --------------------- | --------------------------------- |
| O1/O2v1 | none                | O2v1    | O1/O2v1 | O2a                   | O2a                               |    
| O1/O2v2 | none                | O2v2    | O1/O2v2 | O2afg                 | O2afg                             |
| O1/O2v3 | none                | Na      | O1/O2v3 | O2a                   | O2a                               |
| O1/O2v1 | _wbbYZ_             | O1v1    | O1/O2v1 | Na                    | O1ab                              |
| O1/O2v2 | _wbbYZ_             | O1v2    | O1/O2v2 | Na                    | O1ab                              |
| O1/O2v3 | _wbbYZ_.            | Na      | O1/O2v3 | Na                    | O1ab                              |
| O1/O2v1 | _wbbY_ only         | O1v1    | O1/O2v1 | O1                    | O1a                               |
| O1/O2v2 | _wbbY_ only         | O1v2    | O1/O2v2 | O1                    | O1a                               |
| O1/O2v3 | _wbbY_ only         | Na.     | O1/O2v3 | O1                    | O1a                               |
| O1/O2v1 | _wbbY_ OR _wbbZ_    | O1/O2v1 | Na      | Na                    | Na                                |
| O1/O2v2 | _wbbY_ OR _wbbZ_    | O1/O2v2 | Na      | Na                    | Na                                |
| O1/O2v3 | _wbbY_ OR _wbbZ_    | Na      | Na      | Na                    | Na                                |
| O1/O2v1 | _wbmVW_             | Na      | O1/O2v1 | O2ac                  | O2ac                              |
| O1/O2v2 | _wbmVW_             | Na      | O1/O2v2 | O2ac                  | O2ac                              |
| O1/O2v3 | _wbmVW_             | Na      | O1/O2v3 | O2ac                  | O2ac                              |
| O1/O2v1 | _gmlABD_            | Na      | O1/O2v1 | O2aeh                 | O2aeh                             |       
| O1/O2v2 | _gmlABD_            | Na      | O1/O2v2 | O2aeh                 | O2aeh                             |
| O1/O2v3 | _gmlABD_            | Na      | O1/O2v3 | O2aeh                 | O2aeh                             |
| O1/O2v1 | _wbbY_ AND _wbmVW_  | Na      | O1/O2v1 | O1 (O2ac)<sup>d</sup> | O1 (O2ac)<sup>d</sup>             |
| O1/O2v2 | _wbbY_ AND _wbmVW_  | Na      | O1/O2v2 | O1 (O2ac)<sup>d</sup> | O1 (O2ac)<sup>d</sup>             |
| O1/O2v3 | _wbbY_ AND _wbmVW_  | Na      | O1/O2v3 | O1 (O2ac)<sup>d</sup> | O1 (O2ac)<sup>d</sup>             |

<sup>a</sup> as reported in the ‘Best match locus’ column in the Kaptive output; 
<sup>b</sup> predicted antigenic serotype reported in the ‘Best match type’ column in the Kaptive output (v2.0 and above);   
Na- not applicable

## _Acinetobacter baunannii_ K and OC locus databases

The _A. baumannii_ K (capsule) locus reference database (`Acinetobacter_baumannii_k_locus_primary_reference.gbk`) contains annotated sequences for 241 distinct K loci.
The _A. baumannii_ OC (lipooligosaccharide outer core) locus reference database (`Acinetobacter_baumannii_OC_locus_primary_reference.gbk`) contains annotated sequences for 22 distinct OC loci.



WARNING: These databases have been developed and tested specifically for _A. baumannii_ and may not be suitable for screening other _Acinetobacter_ species. You can check that your assembly is a true _A. baumannii_ by screening for the _oxaAB_ gene e.g. using blastn.

 Database versions:
* Kaptive v0.7.0 and above include the original _A. baumannii_ K and OC locus databases, as described in [Wyres, KL. et al. Microbial Genomics 2020](https://doi.org/10.1099/mgen.0.000339).
* Kaptive v2.0.1 and above include 149 novel primary _A. baumannii_ K locus references as described in Cahill, S.M. et al. 2022. An update to the database for _Acinetobacter baumannii_ capsular polysaccharide locus typing extends the extensive and diverse repertoire of genes found at and outside the K locus. [Microbial Genomics](https://doi.org/10.1099/mgen.0.000878).
* Kaptive v2.0.2 and above include special logic parameters that enable prediction of the capsule polysaccharide type based on KL or the detected combination of a specific KL with 'extra genes' elsewhere in the chromosome as indicated in the table below and described in Cahill, S.M. et al. 2022. An update to the database for _A. baumannii_ capsular polysaccharide locus typing extends the extensive and diverse repertoire of genes found at and outside the K locus. [Microbial Genomics](https://doi.org/10.1099/mgen.0.000878).
* Kaptive v2.0.5 and above includes a further 10 _A. baumannii_ OC locus references (OCL13-OCL22) as described in Sorbello, B. et al. Identification of further variation at the lipooligosaccharide outer core locus in _Acinetobacter baumannii_ genomes and extension of the OCL reference sequence database for Kaptive. _In prep_.

|K locus  |Extra genes |K type |
|:----|:----|:----|
|KL1 |None |K1 |
|KL1 |wzy-GI1,atr25-GI |K1-Wzy/Atr25-GI1 |
|KL1 |wzy-GI1 |K1-Wzy-GI1 |
|KL1 |atr25-GI1 |K1-Atr25-GI |
|KL5 |None |K5 |
|KL5 |atr30-Ph |K5-Atr30-Ph |
|KL19 |None |unknown (KL19) |
|KL19 |wzy-GI1,atr25-GI |K19-Wzy/Atr25-GI1 |
|KL19 |wzy-GI1 |K19-Wzy-GI1 |
|KL24 |None |unknown (KL24) |
|KL24 |wzy-GI2 |K24-Wzy-GI2 |
|KL46 |None |K46 |
|KL46 |atr29-Ph |K46-Atr29-Ph |
|KL127 |None |K127 |
|KL127 |wzy-Ph1 |K127-Wzy-Ph1 |