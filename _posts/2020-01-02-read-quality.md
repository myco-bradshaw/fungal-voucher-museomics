---
title: Read quality and trimming
lesson: 2
time: 1 hour
summary: Check the raw reads, remove adapters, and measure how broken the DNA is.
date: 2020-01-02
---

> **Objectives**
>
> 1. Check raw reads with FastQC and MultiQC.
> 2. Trim adapters and poor bases with fastp.
> 3. Read fragment length and duplication as signs of DNA preservation.
{: .prompt-info }

```bash
cd ~/museomics
mamba activate museomics
```

## Look at the raw reads

FastQC reports on one file at a time. MultiQC puts all the reports on one page, which is what you want when comparing specimens.

```bash
mkdir -p qc/raw
fastqc --threads 4 --outdir qc/raw raw_data/*.fastq
multiqc --outdir qc/multiqc_raw qc/raw
```

Open `qc/multiqc_raw/multiqc_report.html` in a browser.

> **Questions**
>
> 1. Which library has the most adapter sequence? At what position in the read does it start?
> 2. Do any libraries have a GC plot with a shoulder or a second peak? What could cause that?
{: .prompt-question }

## Trim with fastp

fastp finds adapters by checking where the two reads of a pair overlap, which works well for short fragments.

```bash
mkdir -p clean qc/clean
for RUN in $(tail -n +2 samples.tsv | cut -f1); do
  fastp \
    --in1 raw_data/${RUN}_1.fastq --in2 raw_data/${RUN}_2.fastq \
    --out1 clean/${RUN}_1.clean.fastq.gz --out2 clean/${RUN}_2.clean.fastq.gz \
    --detect_adapter_for_pe \
    --thread 4 \
    --json qc/clean/${RUN}.fastp.json --html qc/clean/${RUN}.fastp.html
done
multiqc --outdir qc/multiqc_clean qc/clean
```

> **Don't set a long minimum length.** Workflows for fresh DNA often drop reads under 100 bases. Here that would throw away much of the real signal. fastp's default of 15 is fine, because the assembler ignores reads shorter than its k-mer.
{: .prompt-warning }

## What you should see

| Specimen | Collected | Pairs shorter than a read | Reads with adapter | Bases removed | Duplicates |
|---|---|---|---|---|---|
| *P. samuiensis* | 2001 | 6% | 6.5% | 2.0% | 14% |
| *P. mexicana* | 2000 | 8% | 7.8% | 2.1% | 13% |
| *P. subcubensis* | 1975 | 13% | 13.2% | 3.4% | 15% |
| *P. yungensis* | 1958 | 9% | 9.4% | 2.4% | 14% |
| *P. heimii*, isotype | 1957 | 57% | 57.8% | 12.8% | 25% |
| *Pluteus albostipitatus* | 1949 | 17% | 16.9% | 6.0% | 25% |

These are the numbers we got with fastp 1.x; yours should be within a percent or so.

<figure class="chart">
<img src="/assets/img/fragment-lengths.svg" alt="Six histograms of DNA fragment length. Five peak above 200 base pairs; Psilocybe heimii peaks near 135, below the read length.">
<figcaption>Fragment lengths estimated by fastp from pairs whose reads overlap. The dashed line is the read length, 151 bases. Fragments longer than about 270 bp can't be measured this way: they make up 3% of pairs in <em>P. heimii</em> and 27 to 54% in the others.</figcaption>
</figure>

### How to read it

- **Fragment length.** When a fragment is shorter than the read, the sequencer reads through it into the adapter. That's why the *P. heimii* isotype has adapter in more than half of its reads.
- **Duplicates.** Little starting DNA means more PCR copies of the same molecules, and sequencing deeper gives less and less new information.
- **Age is a weak guide.** The *P. yungensis* voucher is only a year younger than the *P. heimii* isotype, and the *Pluteus* is older than both. How a specimen was dried and stored matters too. The Kew study found the same pattern on a large scale: age explained little of the DNA yield ([Varga et al. 2025](https://doi.org/10.1111/nph.70472)).

> **Questions**
>
> 1. Was your guess from lesson 1 right?
> 2. The *P. heimii* library has more than twice as many read pairs as *P. mexicana*. Using fragment length and duplicates, explain why it may not have twice the useful data.
> 3. Would paired 250-base reads help for *P. heimii*? Why or why not?
{: .prompt-question }
