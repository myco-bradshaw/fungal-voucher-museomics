---
title: Finding contamination
lesson: 4
time: 1.5 hours
summary: Use coverage, GC content and BLAST to separate the fungus from everything else.
date: 2020-01-04
---

> **Objectives**
>
> 1. Measure coverage and GC content for every scaffold.
> 2. Use them, with BLAST hits, to spot scaffolds from other organisms.
> 3. Filter an assembly without throwing away the fungus.
{: .prompt-info }

Scaffolds from one genome share a similar **coverage** and **GC content**. Bacteria or a second fungus usually differ in at least one, so they form their own cloud when you plot the two.

## Coverage and GC for every scaffold

Map the trimmed reads back to their own assembly:

```bash
cd ~/museomics
mkdir -p mapping
for RUN in $(tail -n +2 samples.tsv | cut -f1); do
  ASM=assembly/${RUN}/scaffolds.fasta
  bwa index "$ASM"
  bwa mem -t 4 "$ASM" clean/${RUN}_1.clean.fastq.gz clean/${RUN}_2.clean.fastq.gz \
    | samtools sort -@ 2 -o mapping/${RUN}.bam -
  samtools index mapping/${RUN}.bam
  samtools flagstat mapping/${RUN}.bam > mapping/${RUN}.flagstat.txt
  samtools coverage mapping/${RUN}.bam > mapping/${RUN}.coverage.tsv
  seqkit fx2tab --name --only-id --gc --length "$ASM" > mapping/${RUN}.gc.tsv
done
```

In `mapping/*.coverage.tsv`, column 7 (`meandepth`) is the average coverage of each scaffold.

<img src="/assets/img/coverage-gc.png" alt="Six plots of coverage against GC content, one per specimen. In each, most scaffolds form one cloud between about 40 and 52% GC, and a few scaffolds near 25% GC sit far above it. Pluteus has a second, smaller cloud near 37% GC.">
_Each dot is a scaffold of at least 1,000 bp, and bigger dots are longer scaffolds. Coverage is on a log scale._

Every library has **one main cloud** at about 46 to 49% GC. That's the nuclear genome of the fungus. The dots high above it are the fungus too:

- **Around 25 to 30% GC:** pieces of the mitochondrial genome. In *P. mexicana* it is one scaffold of 76,879 bp at 504×, while the nuclear scaffolds sit near 10×.
- **Around 47% GC:** ribosomal DNA and other repeats.

Now look for what doesn't fit:

- ***Pluteus albostipitatus* has a second, fainter cloud** between 32 and 41% GC: 143 scaffolds, 201 kb in total. It could be another organism, such as a bacterium, or repeats of the fungus itself. The plot can't say which. You need the BLAST step below.
- ***P. heimii* has a few small scaffolds** at 66 to 70% GC, far to the right. They hold long reading frames with no introns, which is typical of bacteria.
- ***P. yungensis* looks clean here**, but lesson 5 finds faint ITS fragments in it that look like a second fungus. A fungus at low coverage hides inside the main cloud, so a clean plot doesn't prove a clean library.

## Test a suspicious scaffold

In lesson 3, the longest *P. samuiensis* scaffold was 352,572 bp, while half of that assembly is in pieces shorter than 2,400 bp. A long scaffold in a broken assembly is often a contaminant with fresher DNA. Coverage (34×) and GC (46%) look normal, so compare it with a relative:

```bash
RUN=SRR22434193
LONGEST=$(head -1 assembly/${RUN}/scaffolds.fasta | tr -d '>')
samtools faidx assembly/${RUN}/scaffolds.fasta "$LONGEST" > longest.fasta

blastn -task blastn -query longest.fasta -subject assembly/SRR22434202/scaffolds.fasta \
  -evalue 1e-20 -culling_limit 1 -outfmt "6 sseqid pident length qstart qend" > longest.tsv

wc -l < longest.tsv
awk '{ bases += $3; same += $2 * $3 } END { print bases " bases aligned, mean identity " same / bases }' longest.tsv
```

224 pieces of the *P. mexicana* assembly line up along 345 kb of it, at 79% identity. A contaminant wouldn't match another *Psilocybe* from end to end, so this is real *P. samuiensis* DNA that happened to assemble well. **Removing it for being too long would have thrown away good data.**

## Name the scaffolds with BlobToolKit

A plot shows that something is different. A BLAST search says what it is. **BlobToolKit** combines the two. This needs NCBI's `nt` database (several hundred GB), so it's a job for a cluster where `nt` is already installed:

```bash
mamba create -n btk -c conda-forge -c bioconda blobtoolkit blast
mamba activate btk

RUN=SRR22434207
DB=/path/to/databases        # CHANGE: the folder that holds nt and taxdump
mkdir -p blob

blastn -task megablast \
  -query assembly/${RUN}/scaffolds.fasta -db $DB/nt \
  -outfmt "6 qseqid staxids bitscore std" \
  -evalue 1e-10 -max_target_seqs 10 -max_hsps 1 \
  -num_threads 16 -out blob/${RUN}.blastn.out

blobtools create --fasta assembly/${RUN}/scaffolds.fasta --taxdump $DB/taxdump blob/${RUN}
blobtools add --hits blob/${RUN}.blastn.out --taxrule bestsumorder --taxdump $DB/taxdump blob/${RUN}
blobtools add --cov mapping/${RUN}.bam blob/${RUN}
blobtk plot -d blob/${RUN} -v blob -o blob/${RUN}.blob.png
```

No `nt` nearby? Copy a few suspicious scaffolds into [NCBI's BLAST page](https://blast.ncbi.nlm.nih.gov/Blast.cgi).

> We haven't tested this section on the workshop libraries, because it needs `nt`. The BLAST settings are the ones in [Alex Bradshaw's published pipeline scripts](https://github.com/myco-bradshaw/Genome-assembly-and-taxonomic-clean-up).
{: .prompt-warning }

## Decide what to remove

Those scripts keep scaffolds that hit **Fungi or nothing at all**, drop the 5% with the lowest coverage, then collect the reads that map to what's left and assemble them again.

> **Keep the "no hit" scaffolds.** Many fungal lineages have few genomes in `nt`. In a poorly known group, scaffolds with no match are probably your fungus.
{: .prompt-tip }

| Situation | What to do |
|---|---|
| You only need known single-copy genes for a tree | Light filtering is enough. Searching with fungal proteins skips most bacteria, and odd copies show up in gene trees |
| You'll describe the genome: size, gene count, gene clusters | Filter carefully and report how |
| A second *fungus* is present | Be careful everywhere: its genes will match your queries too |

> **Questions**
>
> 1. What percentage of reads map back to each assembly? (See the `flagstat` files.) What are the rest?
> 2. The mitochondrial genome and ribosomal DNA are in many copies per cell. Where will they sit on the plot, and how would a strict coverage filter treat them?
> 3. Why might the scaffolds with the lowest coverage in the *P. heimii* assembly still be real?
{: .prompt-question }
