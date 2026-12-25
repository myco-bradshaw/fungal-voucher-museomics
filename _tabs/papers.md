---
title: Papers & methods
icon: fas fa-book-open
order: 4
---

## How each study did it

There is no single standard pipeline. These studies made different choices at nearly every step.

| | [Bradshaw 2024](https://doi.org/10.1073/pnas.2311245121) | [Tremble 2024](https://doi.org/10.1080/00275514.2024.2314963) | [Varga 2025](https://doi.org/10.1111/nph.70472) | [Slot 2026 preprint](https://doi.org/10.64898/2025.12.30.697041) |
|---|---|---|---|---|
| **Group** | *Psilocybe* | Boletaceae | All fungi, Kew | *Psilocybe* |
| **Specimens** | 71 *Psilocybe* + 3 others | 418 | 2,104 extracted; 220 libraries assembled | Fungarium metagenomes plus new and public genomes |
| **DNA extraction** | Silica kit if collected after 1950; phenol-chloroform if before | Silica kit | Six protocols compared | Overnight lysis, phenol-chloroform |
| **Library** | Nextera DNA Flex | Illumina, paired-end | Nextera XT, TruSeq Nano, or TruSeq without shearing | Nextera DNA Flex |
| **Trimming** | fastp | fastp | Trimmomatic or Lighter | fastp |
| **Assembly** | SPAdes, k from 21 to 127 | SPAdes, k = 77, 85, 99, 111, 127 | ABySS, MEGAHIT, SPAdes, MaSuRCA, IDBA-UD | metaSPAdes, k = 21, 77, 85, 99, 111, 127 |
| **Finding genes** | exonerate, 2,983 genes | BUSCO, 1,764 genes | BUSCO and ITSx, for quality | funannotate and exonerate |
| **Trees** | MAFFT, IQ-TREE, ASTRAL-III | MAFFT, IQ-TREE, hybrid ASTRAL | Not built | MAFFT, TrimAl, IQ-TREE |

The Tremble column's methods are taken from the study's [2023 preprint](https://doi.org/10.1101/2023.10.18.563010).

## What the studies found that affects your analysis

- **Names on labels are often wrong.** In *Psilocybe*, 19 of 71 sequenced specimens turned out not to be *Psilocybe* ([Bradshaw et al. 2024](https://doi.org/10.1073/pnas.2311245121)). Barcoding 94 vouchers gave the same warning ([Bradshaw et al. 2022](https://doi.org/10.1128/aem.01498-22)).
- **Age matters less than you'd expect.** In 1,866 extractions at Kew, the fungal class and the extraction protocol explained more of the DNA yield than age did ([Varga et al. 2025](https://doi.org/10.1111/nph.70472)).
- **Old specimens can give good genomes.** A 180-year-old holotype of *Hysterangium nephriticum* gave an assembly with 95% single-copy BUSCO genes ([Varga et al. 2025](https://doi.org/10.1111/nph.70472)).
- **No assembler wins every time.** Reassembling 162 published genomes with several assemblers improved all but 13, raising their BUSCO scores by an average of 21% ([Varga et al. 2025](https://doi.org/10.1111/nph.70472)).
- **Fragmented assemblies still make good trees.** *Psilocybe* assemblies with N50 values from 554 bp to 60 kb went into a phylogeny with strong support at most nodes ([Bradshaw et al. 2024](https://doi.org/10.1073/pnas.2311245121)).

## More fungal studies that used voucher genomes

- [Dirks et al. 2025](https://doi.org/10.1016/j.ympev.2025.108286): 75 draft genomes of lorchels (Discinaceae), from cultures and specimens collected as early as 1960.
- [Bradshaw et al. 2026](https://doi.org/10.1098/rspb.2025.2270): type specimens from Africa and the closest wild relative of *Psilocybe cubensis*.
- [Dentinger et al. 2016](https://doi.org/10.1111/bij.12553): "Tales from the crypt", an early example of genome mining from fungarium specimens.

## Software to cite

[fastp](https://github.com/OpenGene/fastp) · [SPAdes and PathRacer](https://github.com/ablab/spades) · [QUAST](https://github.com/ablab/quast) · [BUSCO](https://busco.ezlab.org/) · [BlobToolKit](https://blobtoolkit.genomehubs.org/) · [ITSx](https://microbiology.se/software/itsx/) · [exonerate](https://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate) · [MAFFT](https://mafft.cbrc.jp/alignment/software/) · [IQ-TREE](https://iqtree.github.io/) · [ASTER/ASTRAL](https://github.com/chaoszhang/ASTER)
