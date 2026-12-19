# DMSP metabolism reference database

Reference proteins and annotation resources for microbial metabolism of dimethylsulfoniopropionate (DMSP), dimethyl sulfide (DMS) and methanethiol (MeSH).

## Contents

| Resource | Contents |
| --- | --- |
| Reference proteins | Protein FASTA files grouped by [DMSP synthesis](01.proteins/01.synthesis/), [degradation](01.proteins/02.degradation/), [transport](01.proteins/03.transport/) and [related metabolism](01.proteins/04.related-metabolism/) |
| [Negative references](01.proteins/05.negative-references/) | Non-target proteins for interpreting similarity searches |
| [DIAMOND references](02.annotation/01.diamond/) | Combined protein reference set for custom searches |
| [KEGG Orthology list](02.annotation/02.kegg/KEGG.txt) | KO identifiers for annotation |
| [Bacterial single-copy markers](03.single_copy_gene_hmm_profiles/) | Ten HMM profiles for abundance normalization |

## Pathway overview

<img width="1008" height="685" alt="image" src="https://github.com/user-attachments/assets/b709556f-5670-45f0-bb50-0db41a1ec324" />


\* In *Burkholderia thailandensis*, BurB produces DMSP, a precursor of virulence-associated compounds.

## Enzyme catalogue

| Pathway | Key enzyme | Taxonomy | KO ID | Annotation method |
| :--- | :--- | :--- | :--- | :--- |
| Met to MeSH | MegL | prokaryotic | K01761 | KEGG |
| Met to DMSP | BurB | prokaryotic | - | Diamond |
| Met to DMSP | DsyB | prokaryotic | K24666 | KEGG |
| Met to DMSP | DSYB | eukaryotic | - | Diamond |
| Met to DMSP | DSYE | eukaryotic | K28066 | KEGG |
| Met to DMSP | DsyG | prokaryotic | - | Diamond |
| Met to DMSP | DsyGD | prokaryotic | K28065 | KEGG |
| Met to DMSP | MmtN | prokaryotic | K28064 | KEGG |
| Met to DMSP | TpMMT | eukaryotic | - | Diamond |
| DMSP transporter | DmpXWV (marker: DmpX) | prokaryotic | - | Diamond |
| DMSP transporter | SAR11_1336 | prokaryotic | - | Diamond |
| DMSP transporter | BCCT | prokaryotic | - | TCDB |
| DMSP to DMS | Alma | eukaryotic | - | Diamond |
| DMSP to DMS | DddD | prokaryotic | K28073 | KEGG |
| DMSP to DMS | DddX | prokaryotic | K28072 | KEGG |
| DMSP to DMS | DddL/Q | prokaryotic | K16953 | KEGG |
| DMSP to DMS | DddP | prokaryotic and eukaryotic | K28067 | KEGG |
| DMSP to DMS | DddW | prokaryotic and eukaryotic | K28068 | KEGG |
| DMSP to DMS | DddF | eukaryotic | - | Diamond |
| DMSP to DMS | DddY | prokaryotic | K28069 | KEGG |
| DMSP to DMS | DddK | prokaryotic | - | Diamond |
| DMSP to DMS | DddU | prokaryotic | - | Diamond |
| Acrylate to Acryloyl-CoA | AcuN | prokaryotic | K28070 | KEGG |
| Acrylate to Acryloyl-CoA | PrpE | prokaryotic | K01908 | KEGG |
| Acryloyl-CoA to 3HP-CoA or MTA-CoA to MeSH | AcuH (also known as AcuK) | prokaryotic | K28071 | KEGG |
| Acryloyl-CoA to Propionyl-CoA | AcuI | prokaryotic | K19745 | KEGG |
| 3HP-CoA to MalSA | DddA | prokaryotic | K28060 | KEGG |
| 3HP-CoA to MalSA | DddB | prokaryotic | K28061 | KEGG |
| MalSA to acetyl-CoA | DddC | prokaryotic | K00140 | KEGG |
| DMSP to MMPA | DmdA | prokaryotic | K17486 | KEGG |
| DMSP to MMPA | DmdA_like | prokaryotic | - | Diamond |
| MMPA to MMPA-CoA | DmdB | prokaryotic | K20034 | KEGG |
| MMPA-CoA to MTA-CoA | DmdC | prokaryotic | K20035 | KEGG |
| MTA-CoA to MeSH | DmdD | prokaryotic | K20036 | KEGG |
| DMSO to DMS | TorZ/DorA | prokaryotic | K07812 | KEGG |
| DMSO to DMS | DmsABC (marker: DmsA) | prokaryotic | K07306 | KEGG |
| DMS to DMSO | DdhABC (marker: DdhA) | prokaryotic | K16964 | KEGG |
| DMS to DMSO | Tmm | prokaryotic | K18277 | KEGG |
| DMS to DMSO | DsoABCDEF (marker: DsoB) | prokaryotic | - | Diamond |
| DMS to MeSH | DmoAB (marker: DmoA) | prokaryotic | K16967 | KEGG |
| MeSH to S | MtoX | prokaryotic | K17285 | KEGG |
| MeSH to DMS | MddA | prokaryotic and eukaryotic | K21310 | KEGG |
| MeSH to DMS | MddH | prokaryotic | - | Diamond |
| MeSH to DMS | MddM1 | prokaryotic | - | Diamond |
| MeSH to DMS | MddM2 | prokaryotic | - | Diamond |
| DMS to CH4 | MtsAB (marker: MtsA) | prokaryotic | K16954 | KEGG |
| DMS to CH4 | MtsD | prokaryotic | - | Diamond |
| DMS to CH4 | MtsF | prokaryotic | - | Diamond |
| DMS to CH4 | MtsH | prokaryotic | - | Diamond |

## Annotation method

### KEGG annotation

For entries marked with “KEGG”, you can use a KEGG annotation program such as [BlastKOALA](https://www.kegg.jp/blastkoala/), [GhostKOALA](https://www.kegg.jp/ghostkoala/), [KofamKOALA](https://www.genome.jp/tools/kofamkoala/), or [DeepKOALA](https://www.genome.jp/tools/deepkoala/).

### Diamond blast

For entries marked “Diamond”, use the [DIAMOND reference set](02.annotation/01.diamond/). The [negative references](01.proteins/05.negative-references/) help distinguish non-target hits when screening for DmdA-like proteins, DddK, MddH and TpMMT.

Run the following commands from the repository root with DIAMOND installed. Replace `nonredundant_genes.faa` with your predicted protein FASTA. This example builds an index from the reference sequences and reports the top hit with at least 40% identity and 70% coverage of both query and subject.

```bash
mkdir -p results
diamond makedb --in 02.annotation/01.diamond/Diamond_reference_proteins.faa --db results/dmsp
diamond blastp --db results/dmsp --query nonredundant_genes.faa \
  --out results/dmsp_hits.tsv --outfmt 6 --max-target-seqs 1 \
  --id 40 --query-cover 70 --subject-cover 70
```

#### Interpreting DmdA-like hits

DmdA was first identified in Ruegeria pomeroyi (https://www.science.org/doi/10.1126/science.1130657) and is assigned to K17486. More recently, functional dmdA_like genes have been reported in SAR92 (https://journals.asm.org/doi/10.1128/mbio.01467-23), as well as in Vibrio and Psychrobacter (https://journals.asm.org/doi/10.1128/aem.01806-21). The SAR92 dmdA_like sequences cannot be annotated by BlastKOALA, whereas the dmdA_like genes from Vibrio and Psychrobacter are assigned to K00605 (gcvT / AMT, glycine cleavage system T protein, aminomethyltransferase). Additionally, between the canonical DmdA clade and these newly reported dmdA-like sequences, the phylogenetic tree contains several previously described non-dmdA genes. These together indicate these newly reported dmdA_like sequences are substantially diverged from the canonical Ruegeria DmdA. Therefore, the database uses a separate BLASTP screen for these DmdA-like proteins.

![Phylogenetic context of DmdA-like proteins](https://github.com/user-attachments/assets/e4d331af-9835-4bea-bb85-43521d8e5535)

### TCDB annotation

Use [TCDB](https://www.tcdb.org/) for BCCT family transporters. For this annotation, we assume that all BCCT family transporters import DMSP.

## Normalization of relative abundance (metagenomes)

Normalize prokaryotic target gene abundance against the [ten bacterial single-copy markers](03.single_copy_gene_hmm_profiles/) to estimate the proportion of community cells carrying a target gene. See the [marker-based normalization reference](https://www.nature.com/articles/s41467-019-08844-4).

## Contact

Interested in DMSP research? Explore the [Jonathan Todd Research Group](https://www.jonathantoddresearchgroup.com/) or visit [Jonathan Todd’s profile at the Quadram Institute](https://quadram.ac.uk/jonathan-todd/).

- <zhuxiaoyu096@gmail.com>
- <Jonathan.todd@quadram.ac.uk>

## Citation

1. [Predicted shifts in bacterial and algal contributions to DMSP and DMS dynamics during a coastal spring–summer bloom](https://doi.org/10.1093/ismejo/wrag141). *The ISME Journal* (2026), wrag141.
2. [The microbial making and breaking of dimethylsulfoniopropionate and related compounds](https://www.nature.com/articles/s41564-026-02487-0). *Nature Microbiology* **11**, 2945–2962 (2026).

## Change log

### 2026-12-17

- Reorganized the database into directories for reference proteins, annotation resources and single-copy marker profiles.
- Added [DddF reference sequences](01.proteins/02.degradation/DddF.faa) to the DMSP degradation dataset.
