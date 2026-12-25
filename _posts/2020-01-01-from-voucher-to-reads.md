---
title: From voucher to reads
lesson: 1
time: 45 minutes
summary: How specimen age, storage and lab choices shape the data you get.
date: 2020-01-01
---

> **Objectives**
>
> 1. Explain why DNA from a dried specimen differs from DNA from a culture.
> 2. Record the specimen details your analysis will depend on.
> 3. Predict how lab choices will show up in the reads.
{: .prompt-info }

## What museomics is

**Museomics** is large-scale molecular study of museum specimens. For fungi, that usually means shotgun sequencing all the DNA in a small piece of a dried mushroom.

It's worth the trouble because of what's in the cabinet. A **type specimen** is the one a species name is tied to, so its sequence settles what the name means. Of the 74 specimens sequenced for the *Psilocybe* phylogeny, 23 were types ([Bradshaw et al. 2024](https://doi.org/10.1073/pnas.2311245121)).

## What's different about this DNA

| In the specimen | In your data | Lesson |
|---|---|---|
| DNA has broken into short pieces | Read pairs overlap or run into the adapter | [2]({% link _posts/2020-01-02-read-quality.md %}) |
| There isn't much DNA | More PCR duplicates, lower coverage | [2]({% link _posts/2020-01-02-read-quality.md %}) |
| Coverage is low and uneven | Assemblies in many small pieces | [3]({% link _posts/2020-01-03-assembly.md %}) |
| Bacteria, molds, insects and people have touched it | Contigs from other organisms | [4]({% link _posts/2020-01-04-contamination.md %}) |
| The label may be wrong | A "species" that lands in another genus | [5]({% link _posts/2020-01-05-check-the-name.md %}) |

Because the reads come from everything in the sample, treat each assembly as a **metagenome** that is mostly, but not only, your fungus.

## Sampling

Sampling destroys part of a specimen that can't be replaced, so take as little as will work.

- **Get written permission** from the collection, and follow its destructive sampling policy.
- **Take spore-bearing tissue** (gills, pores or other hymenium). The *Psilocybe* studies used 5 to 15 mg.
- **Avoid the substrate:** soil, dung or wood bring their own DNA.
- **Clean tools between specimens.** At Kew, tools were sterilized between samples and UV-treated.
- **Include an extraction blank** in every batch, and sequence or at least quantify it.

### Record these for every sample

| Field | Why you'll need it |
|---|---|
| Collection code and accession number | Links every sequence back to the specimen |
| Name on the label, and type status | The hypothesis you'll test in lesson 5 |
| Collection date and place | Explains DNA quality, and is needed for SRA submission |
| Tissue and weight | Explains yield |
| Extraction and library method | Decides how to read lesson 2's plots |

## Lab choices that change the analysis

For the full steps, see the [lab protocol]({{ '/lab/' | relative_url }}). These are the choices you'll notice later in the data.

**Extraction.** In the *Psilocybe* study, specimens collected after 1950 were extracted with a silica column kit and older ones with phenol-chloroform. The comparison of six protocols at Kew points the same way: methods without a silica column (CTAB and PTB lysis) gave more DNA ([Varga et al. 2025](https://doi.org/10.1111/nph.70472)).

**Library.** Kew's team looked at the fragment-size trace for each extract and skipped the shearing step when only short fragments were left. They found the trace more useful than the DNA integrity number (DIN).

> **A note on ancient DNA damage.** Old DNA often has C-to-T changes near the ends of molecules, and tools such as [mapDamage](https://doi.org/10.1093/bioinformatics/btt193) measure them. Our libraries were made with Nextera, which cuts molecules as it adds adapters. Many read ends are therefore new cuts, not original ends, so the usual damage plot would be hard to interpret here.
{: .prompt-tip }

> **Questions**
>
> 1. You can sequence only one of two specimens: a 1957 isotype, or a 2001 collection of the same species. What would each one let you say?
> 2. Look at [the specimens]({{ '/data/' | relative_url }}). Which do you expect to have the most broken DNA? Write down your guess, and check it in lesson 2.
> 3. An extraction blank yields a small amount of DNA. What would you do before sequencing the batch?
{: .prompt-question }
