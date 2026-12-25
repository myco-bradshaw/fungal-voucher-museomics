---
title: Lab protocol
icon: fas fa-vial
order: 3
---

How to get from a dried specimen to a sequencing library. The steps come from two studies:

- **The *Psilocybe* protocol** used for 74 fungarium specimens, 71 of them sampled as *Psilocybe* ([Bradshaw et al. 2024](https://doi.org/10.1073/pnas.2311245121)), with the changes made in a later preprint ([Slot et al. 2026](https://doi.org/10.64898/2025.12.30.697041)).
- **The Kew fungarium protocol**, which compared six extraction methods over 2,524 extractions from 2,104 specimens ([Varga et al. 2025](https://doi.org/10.1111/nph.70472)).

Steps marked **Tip** are general lab advice and don't come from the papers.

> **You don't need the lab to take the workshop.** The [lessons]({{ '/lessons/' | relative_url }}) use public reads. This page is for when you're ready to sequence your own specimens.
{: .prompt-info }

## At a glance

| Step | *Psilocybe* 2024 | Kew 2025 |
|---|---|---|
| **Tissue** | 5–15 mg of gill tissue | 1–2 mm³ of spore-bearing tissue where possible (average 15 mg) |
| **Grinding** | BeadBug, 120 s | SPEX homogenizer, 1 min, repeated until fine |
| **Extraction** | Silica column kit if collected after 1950; phenol-chloroform if before | CTAB or PTB lysis with chloroform, or one of three column kits |
| **Library** | Nextera DNA Flex | Nextera XT, TruSeq Nano, or TruSeq Nano without shearing |
| **Sequencing** | NovaSeq 6000, 2 × 150 bp | NovaSeq 6000 or HiSeq X, 2 × 150 bp |

## Which extraction should I use?

| Your specimen | Start with |
|---|---|
| Collected after 1950 | [Route A](#route-a-silica-column-kit), the column kit. It's quick and avoids phenol |
| Collected before 1950, or a type you can sample only once | [Route B](#route-b-phenol-chloroform), phenol-chloroform |
| You want the most DNA, or have a large batch and a small budget | [Route C](#route-c-ctab-or-ptb), CTAB or PTB |

The 1950 cutoff is the one used in the *Psilocybe* study. It's a practical rule, not a tested threshold.

At Kew, the methods without a silica column gave more DNA:

| Method | Type | Mean total DNA |
|---|---|---|
| CTAB | Chloroform | 5.60 µg |
| CTAB, overnight with proteinase K | Chloroform | 3.99 µg |
| DNeasy Blood & Tissue | Column | 1.80 µg |
| PTB | Chloroform | 1.45 µg |
| GENECLEAN Ancient DNA | Column | 0.44 µg |
| Qiagen Plant Mini | Column | 0.20 µg |

These are plain averages over different specimens, and yields varied enormously. Once taxonomy, age and climate were accounted for, both CTAB methods and PTB did clearly better than the Qiagen Plant kit. The authors suggest that avoiding the column matters more than the choice of lysis buffer.

## Before you start

- **Get written permission** for destructive sampling from the collection. For specimens from other countries, check Nagoya Protocol and CITES rules.
- **Tip: include an extraction blank** in every batch. It's a tube with no tissue that goes through every step.
- **Tip: work apart from PCR products**, and from fresh fungal material, if you can. Old DNA is easily swamped by new DNA.

> **Hazards.** Phenol causes severe burns, chloroform and β-mercaptoethanol are toxic, and ethanol and isopropanol are flammable. Work in a fume hood with a lab coat, eye protection and suitable gloves, and collect the waste separately. **Never mix bleach with chloroform or with kit buffers that contain guanidine**: it makes toxic gas. Read the safety data sheets and follow your institution's rules.
{: .prompt-danger }

## 1. Sample the specimen

1. Take **5 to 15 mg** of hymenophore (gills, pores or other spore-bearing tissue). Avoid soil, dung, wood and host tissue.
2. Sterilize tools between specimens. Kew also treated them routinely with UV.
3. For very small mushrooms, work on a sterile tray under a dissecting microscope.
4. Record the accession number, collection date, tissue and weight.

More tissue doesn't buy much. At Kew, the weight of the sample was only weakly related to the DNA it gave (R² = 0.08), so there's little reason to take a big piece.

## 2. Grind it

1. Put the tissue in a **2.0 mL screw-cap tube** with one 3.0 mm and eight 1.5 mm stainless steel beads.
2. Shake in a BeadBug homogenizer for **120 s at 3,500 rpm**.
3. Check that you have a fine powder. If not, repeat. Kew added sterile silica powder to stubborn samples.

## 3. Extract the DNA

### Route A: silica column kit

*Psilocybe* 2024, for specimens collected after 1950. It uses the Monarch Genomic DNA Purification Kit (NEB T3010, now sold as the [Monarch Spin gDNA Extraction Kit](https://www.neb.com/en-us/products/t3010-monarch-spin-gdna-extraction-kit)). What the study specified or changed is in bold. Everything else follows the [kit instructions](https://www.neb.com/en-us/protocols/quick-protocol-for-extraction-and-purification-of-genomic-dna-using-the-monarch-genomic-dna-purification-kit-neb-t3010), so use the version that comes with your kit.

1. Add **400 µL Tissue Lysis Buffer, twice the usual volume**, and 10 µL proteinase K. Vortex.
2. Incubate at 56 °C for **1 h**, with shaking.
3. Spin at 12,000 × g for 3 min, and move the liquid to a new tube.
4. Add 3 µL RNase A and incubate at 56 °C for at least 5 min.
5. Add gDNA Binding Buffer and pulse-vortex for 5 to 10 s. The kit uses 400 µL for the normal lysis volume.
6. Load the column. Spin at 1,000 × g for 3 min to bind the DNA, then at more than 12,000 × g for 1 min.
7. Wash twice with **550 µL gDNA Wash Buffer** each time (the kit says 500 µL). Spin at 12,000 × g for 1 min after each wash.
8. Add 35 to 100 µL elution buffer heated to 60 °C. Wait 1 min, then spin at more than 12,000 × g for 1 min.

> **Check step 5 before you use this.** The paper doesn't say whether the binding buffer was doubled along with the lysis buffer. Keeping the kit's 2:1 ratio would mean about 800 µL, which is too much for one load of the column.
{: .prompt-warning }

### Route B: phenol-chloroform

*Psilocybe* 2024, for specimens collected before 1950, including many types.

**Lysis**

1. Lyse as in Route A, steps 1 and 2: double lysis buffer, 56 °C, 1 h.

**Clean up with phenol**

1. Move all of the lysate to a Phase Lock Gel Light tube. Add an **equal volume** of phenol:chloroform:isoamyl alcohol (25:24:1, pH 8.0).
2. Mix by gentle inversion on a tube rotator for **15 min**.
3. Spin at 14,000 × g for **10 min**.
4. Move the top, watery layer to a new phase-lock tube, and repeat steps 1 to 3 once.

**Precipitate**

1. Move the top layer to a new tube. Add 5 M NaCl to a final concentration of **0.3 M**, then **two volumes** of room-temperature absolute ethanol.
2. Invert 20 times, and leave at −20 °C **overnight**.
3. Spin at 14,000 × g for 5 min, and pour off the liquid.
4. Wash the pellet **twice** with fresh, ice-cold 70% ethanol.
5. Air-dry for 15 min at room temperature.
6. Dissolve in **150 µL** elution buffer from the Monarch kit.

> **How much salt?** Multiply your volume by 0.064. For 400 µL, add 25.5 µL of 5 M NaCl, then about 850 µL ethanol. You'll need a 2 mL tube.
{: .prompt-tip }

**What changed in the 2026 preprint.** The newer *Psilocybe* work used this route with a longer lysis and an extra step at the end:

| Step | 2024 | 2026 preprint |
|---|---|---|
| Lysis buffer | Double the kit volume | 500 µL, plus 10 µL proteinase K |
| Lysis time | 1 h at 56 °C | **Overnight** at 56 °C, shaking at 800 rpm |
| RNase A | Not mentioned for this route | 7 µL, 1 h at 56 °C |
| Phase-lock tubes | Bought | Homemade, with high-vacuum grease |
| Mixing with phenol | 15 min | 10 min |
| After elution | Nothing | 75 µL cleaned with the Zymo DNA Clean & Concentrator-5 kit, using **5× binding buffer** to keep short fragments |

### Route C: CTAB or PTB

Kew 2025. The two buffers share the same steps after lysis.

**Lysis**, one of:

- **CTAB:** 750 µL CTAB buffer heated to 65 °C, with 3 µL β-mercaptoethanol. Shake at 65 °C. For the overnight version, add 25 µL proteinase K too.
- **PTB:** 690 µL PTB buffer heated to 37 °C. Keep at 37 °C overnight.

**Clean up and precipitate**

1. Add **750 µL** chloroform:isoamyl alcohol (24:1). Shake at room temperature for **1 h**.
2. Spin at 8,600 × g for 10 min, and move the top layer to a new tube.
3. Add **two volumes** of isopropanol at −20 °C. Leave at −20 °C for **2 weeks**.
4. Spin at 1,000 × g for 5 min, and pour off the liquid.
5. Add 500 µL of 70% ethanol. Shake slowly at room temperature for 1 h.
6. Spin at 1,000 × g for 3 min, and pour off the liquid. If the pellet is dark, repeat steps 5 and 6.
7. Dry the pellet in a clean fume hood, then dissolve it in 30 to 100 µL of ultrapure water or TE.

> **Planning a library with Nextera?** Dissolve the pellet in 10 mM Tris-HCl, pH 7.5 to 8.5, not in TE. [Illumina's guide](https://sapac.support.illumina.com/content/dam/illumina-support/documents/documentation/chemistry_documentation/illumina_prep/1000000025416_12_idp.pdf) asks for less than 1 mM EDTA, and for DNA free of phenol and ethanol.
{: .prompt-tip }

## 4. Measure the DNA

1. **Amount.** Use a fluorometer, such as a Qubit or Quantus. Tip: don't trust a NanoDrop here, because RNA, phenol and pigments inflate the reading.
2. **Fragment size.** Run a TapeStation or Bioanalyzer, and **look at the trace itself**. Kew found it more useful than the DNA integrity number (DIN).
3. **The blank.** Tip: if it has measurable DNA, find out why before you sequence the batch.

## 5. Check the identity first

Sanger-sequence the ITS region before paying for a genome. At Kew, 130 of 771 ITS sequences turned out to be contaminants, and 359 more were of poor quality.

| Study | ITS primers |
|---|---|
| Kew 2025 | ITS1F, ITS2, ITS3, ITS4 and ITS4B, for ITS1, ITS2 or the whole region |
| [*Psilocybe* barcoding, 2022](https://doi.org/10.1128/aem.01498-22) | ITS-8F `AGTCGTAACAAGGTTTCCGTAGGTG` and ITS-6R `TTCCCGCTTCACTCGCAGT`, designed for Agaricomycetes |

Failed PCR doesn't rule out a genome. The fragments may just be too short, in which case try ITS1 or ITS2 alone.

## 6. Build the library

Choose by looking at the fragment trace. This is Kew's scheme:

| What the trace shows | Library | Shearing | DNA needed |
|---|---|---|---|
| Plenty of long fragments, very little DNA | Nextera XT | By enzyme | More than 1 ng |
| Plenty of long fragments, enough DNA | TruSeq DNA Nano | Mechanical | More than 100 ng |
| Only short fragments, under 1 kb | TruSeq DNA Nano, **shearing skipped** | None | More than 100 ng |

The *Psilocybe* studies used one kit for everything: **Nextera DNA Flex**, now called [Illumina DNA Prep](https://www.illumina.com/products/by-type/sequencing-kits/library-prep-kits/illumina-dna-prep.html). It takes 1 to 500 ng, and small amounts need more PCR cycles: 12 cycles for 1 to 9 ng, down to 5 for 50 ng or more. More cycles usually mean more duplicate reads.

> **Nextera cuts DNA that is already short.** That gives very short inserts, which you'll see as adapter sequence in [lesson 2]({% link _posts/2020-01-02-read-quality.md %}). If the trace shows only short fragments, a kit that skips shearing keeps more of each molecule.
{: .prompt-tip }

## 7. Sequence

- Ask for **paired-end, 2 × 150 bp** Illumina reads. Both studies used this.
- **How many reads?** Half of the 74 libraries in the 2024 *Psilocybe* study have between 43 and 54 million read pairs. For a 50 Mb genome, 50 million pairs is about 300× before trimming and contamination.
- Kew also found that larger libraries gave more complete genomes, with the benefit clearest above 40 million reads.
- **Tip:** if you're unsure about a batch, sequence it lightly first, run [lessons 2 to 4]({{ '/lessons/' | relative_url }}), and pay for depth only on the libraries that work.

At Kew, 722 extracts were checked for fragment size, 442 went on to library preparation, and 396 were sequenced. **Plan for losses.**

## Supplies named in the papers

| Item | Used in |
|---|---|
| BeadBug homogenizer (Sigma-Aldrich Z763713); 3.0 mm and 1.5 mm stainless steel beads | *Psilocybe* |
| Monarch Genomic DNA Purification Kit (NEB T3010S) | *Psilocybe* |
| Phase Lock Gel Light tubes (QuantaBio 2302820) | *Psilocybe* 2024 |
| OmniPur phenol:chloroform:isoamyl alcohol 25:24:1, pH 8.0 (MilliporeSigma D05686) | *Psilocybe* 2024 |
| DNA Clean & Concentrator-5 (Zymo) | *Psilocybe* 2026 preprint |
| Nextera DNA Flex Library Prep (Illumina 20018704) | *Psilocybe* |
| CTAB or PTB buffer; chloroform:isoamyl alcohol 24:1; β-mercaptoethanol; proteinase K | Kew |
| Nextera XT and TruSeq DNA Nano (Illumina) | Kew |

Catalog numbers are the ones printed in the papers. Check for current versions before you order.
