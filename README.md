# DMSP metabolism reference database

Reference proteins and annotation resources for microbial metabolism of dimethylsulfoniopropionate (DMSP), dimethyl sulfide (DMS) and methanethiol (MeSH). The [gene catalogue](#gene-catalogue) and [pathway maps](#pathway-maps) connect each transformation to its target genes, taxonomic scope and annotation method.

## Repository contents

| Resource | Contents |
| --- | --- |
| Reference proteins | Protein FASTA files grouped by [DMSP synthesis](01.proteins/01.synthesis/), [degradation](01.proteins/02.degradation/), [transport](01.proteins/03.transport/) and [related metabolism](01.proteins/04.related-metabolism/) |
| [Negative references](01.proteins/05.negative-references/) | Non-target proteins for interpreting similarity searches |
| [DIAMOND references](02.annotation/01.diamond/) | Combined protein reference set for custom searches |
| [KEGG Orthology list](02.annotation/02.kegg/KO_list.txt) | KO identifiers for annotation |
| [Bacterial single-copy markers](03.single_copy_gene_hmm_profiles/) | Ten HMM profiles for abundance normalization |

## Search predicted proteins

Run the following commands from the repository root with DIAMOND installed. Replace `nonredundant_genes.faa` with your predicted protein FASTA. This example builds an index from the reference sequences and reports the top hit with at least 40% identity and 70% coverage of both query and subject.

```bash
mkdir -p results
diamond makedb --in 02.annotation/01.diamond/Diamond_reference_proteins.faa --db results/dmsp
diamond blastp --db results/dmsp --query nonredundant_genes.faa \
  --out results/dmsp_hits.tsv --outfmt 6 --max-target-seqs 1 \
  --id 40 --query-cover 70 --subject-cover 70
```

Consult the [annotation methods](#choosing-an-annotation-method) for gene-specific methods and interpretation of DmdA-like hits.

## Pathway maps

![DMSP metabolism pathway map](https://github.com/user-attachments/assets/9a410f77-1a9f-4744-a422-91285e71595f)

In *Burkholderia thailandensis*, BurB produces DMSP, a precursor of virulence-associated compounds.

![Related organosulfur transformations](https://github.com/user-attachments/assets/2af735ba-a180-4040-8122-c14c86b6c25e)

AcuH is also known as AcuK.

## Gene catalogue

| Pathway | Key gene | Taxonomy | Annotation method |
| :--- | :--- | :--- | :--- |
| Met to MeSH | megL | prokaryotic | K01761 |
| Met to DMSP | burB | prokaryotic | custom database |
| Met to DMSP | dsyB | prokaryotic | K24666 |
| Met to DMSP | DSYB | eukaryotic | custom database |
| Met to DMSP | DSYE | eukaryotic | K28066 |
| Met to DMSP | dsyG | prokaryotic | custom database |
| Met to DMSP | dsyGD | prokaryotic | K28065 |
| Met to DMSP | mmtN | prokaryotic | K28064 |
| Met to DMSP | TpMMT | eukaryotic | custom database |
| Met to DMSP | MMT | eukaryotic (plant) | custom database |
| DMSP transporter | dmpX | prokaryotic | custom database |
| DMSP transporter | SAR11_1336 | prokaryotic | custom database |
| DMSP transporter | BCCT | prokaryotic | TCDB database |
| DMSP to DMS | Alma | eukaryotic | custom database |
| DMSP to DMS | dddD | prokaryotic | K28073 |
| DMSP to DMS | dddX | prokaryotic | K28072 |
| DMSP to DMS | dddL/Q | prokaryotic | K16953 |
| DMSP to DMS | dddP | prokaryotic and eukaryotic | K28067 |
| DMSP to DMS | dddW | prokaryotic and eukaryotic | K28068 |
| DMSP to DMS | dddF | eukaryotic | custom database |
| DMSP to DMS | dddY | prokaryotic | K28069 |
| DMSP to DMS | dddK | prokaryotic | custom database |
| DMSP to DMS | dddU | prokaryotic | custom database |
| Acrylate to Acryloyl-CoA | acuN | prokaryotic | K28070 |
| Acrylate to Acryloyl-CoA | prpE | prokaryotic | K01908 |
| Acryloyl-CoA to 3HP-CoA or MTA-CoA to MeSH | acuH | prokaryotic | K28071 |
| Acryloyl-CoA to Propionyl-CoA | acuI | prokaryotic | K19745 |
| 3HP-CoA to MalSA | dddA | prokaryotic | K28060 |
| 3HP-CoA to MalSA | dddB | prokaryotic | K28061 |
| MalSA to acetyl-CoA | dddC | prokaryotic | K00140 |
| DMSP to MMPA | dmdA | prokaryotic | K17486 |
| DMSP to MMPA | dmdA_like | prokaryotic | custom database |
| MMPA to MMPA-CoA | dmdB | prokaryotic | K20034 |
| MMPA-CoA to MTA-CoA | dmdC | prokaryotic | K20035 |
| MTA-CoA to MeSH | dmdD | prokaryotic | K20036 |
| DMSO to DMS | torZ/dorA | prokaryotic | K07812 |
| DMSO to DMS | dmsABC | prokaryotic | K07306 (dmsA) |
| DMS to DMSO | ddhABC | prokaryotic | K16964 (ddhA) |
| DMS to DMSO | tmm | prokaryotic | K18277 |
| DMS to DMSO | dsoABCDEF | prokaryotic | custom database (dsoB) |
| DMS to MeSH | dmoAB | prokaryotic | K16967 (dmoA) |
| MeSH to S | mtoX | prokaryotic | K17285 |
| MeSH to DMS | mddA | prokaryotic and eukaryotic | K21310 |
| MeSH to DMS | mddH | prokaryotic | custom database |
| MeSH to DMS | mddM1 | prokaryotic | custom database |
| MeSH to DMS | mddM2 | prokaryotic | custom database |
| DMS to CH4 | mtsAB | prokaryotic | K16954 (mtsA) |
| DMS to CH4 | mtsD | prokaryotic | custom database |
| DMS to CH4 | mtsF | prokaryotic | custom database |
| DMS to CH4 | mtsH | prokaryotic | custom database |

## Choosing an annotation method

Use the [KO list](02.annotation/02.kegg/KO_list.txt) with [BlastKOALA](https://www.kegg.jp/blastkoala/) or [KofamScan](https://github.com/takaram/kofam_scan). The authors favour BlastKOALA for fragmented proteins in metatranscriptomes. Use [TCDB](https://www.tcdb.org/) for BCCT family transporters.

For entries marked “custom database”, use the [DIAMOND reference set](02.annotation/01.diamond/). The [negative references](01.proteins/05.negative-references/) help distinguish non-target hits when screening for DmdA-like proteins, DddK, MddH and TpMMT.

### Interpreting DmdA-like hits

DmdA was first identified in Ruegeria pomeroyi (https://www.science.org/doi/10.1126/science.1130657) and is assigned to K17486. More recently, functional dmdA_like genes have been reported in SAR92 (https://journals.asm.org/doi/10.1128/mbio.01467-23), as well as in Vibrio and Psychrobacter (https://journals.asm.org/doi/10.1128/aem.01806-21). The SAR92 dmdA_like sequences cannot be annotated by BlastKOALA, whereas the dmdA_like genes from Vibrio and Psychrobacter are assigned to K00605 (gcvT / AMT, glycine cleavage system T protein, aminomethyltransferase). Additionally, between the canonical DmdA clade and these newly reported dmdA-like sequences, the phylogenetic tree contains several previously described non-dmdA genes. These together indicate these newly reported dmdA_like sequences are substantially diverged from the canonical Ruegeria DmdA. Therefore, the database uses a separate BLASTP screen for these DmdA-like proteins.

![Phylogenetic context of DmdA-like proteins](https://github.com/user-attachments/assets/e4d331af-9835-4bea-bb85-43521d8e5535)

## Metagenomic abundance

Normalize prokaryotic target gene abundance against the ten bacterial single-copy markers to estimate the proportion of community cells carrying a target gene. See the [marker-based normalization reference](https://www.nature.com/articles/s41467-019-08844-4).

## Citation

1. [Predicted shifts in bacterial and algal contributions to DMSP and DMS dynamics during a coastal spring–summer bloom](https://doi.org/10.1093/ismejo/wrag141). *The ISME Journal* (2026), wrag141.
2. [The microbial making and breaking of dimethylsulfoniopropionate and related compounds](https://www.nature.com/articles/s41564-026-02487-0). *Nature Microbiology* **11**, 2945–2962 (2026).
