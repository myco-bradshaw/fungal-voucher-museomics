---
title: Checking the name on the label
lesson: 5
time: 1.5 hours
summary: Pull barcode genes out of an assembly and test the identification.
date: 2020-01-05
---

> **Objectives**
>
> 1. Extract the ITS barcode from a shotgun assembly.
> 2. Test a label against type specimens with BLAST and a tree.
> 3. Extract protein-coding barcodes from fragmented assemblies.
{: .prompt-info }

Always do this before the big analyses. In the *Psilocybe* study, 19 of 71 specimens turned out not to be *Psilocybe*, and four more had been given the wrong species name ([Bradshaw et al. 2024](https://doi.org/10.1073/pnas.2311245121)).

## Find ITS in the assembly

Ribosomal DNA has many copies per genome, so ITS often assembles well even from a poor library.

First, use BLAST to find the scaffolds that carry it. `its_references.fasta` holds 120 GenBank sequences, and names ending in `_TYPE` come from type material. Then **ITSx** marks where ITS1, 5.8S and ITS2 start and end:

```bash
cd ~/museomics
curl -L -O {{ site.url }}{{ site.baseurl }}/assets/files/its_references.fasta
mkdir -p barcodes
makeblastdb -in its_references.fasta -dbtype nucl -out barcodes/its_ref

tail -n +2 samples.tsv | cut -f1,2 | while read RUN NAME; do
  # scaffolds that match any reference
  blastn -query assembly/${RUN}/scaffolds.fasta -db barcodes/its_ref \
    -evalue 1e-10 -outfmt "6 qseqid" | sort -u > barcodes/${RUN}.ids
  samtools faidx -r barcodes/${RUN}.ids assembly/${RUN}/scaffolds.fasta > barcodes/${RUN}.rdna.fasta

  # cut out the full ITS region
  ITSx -i barcodes/${RUN}.rdna.fasta -o barcodes/${RUN} -t F --save_regions none --cpu 4 < /dev/null

  # put the specimen name in front of each sequence name
  sed "s/>/>${NAME}__/; s/|.*//" barcodes/${RUN}.full.fasta > barcodes/${RUN}.its.fasta
done
cat barcodes/*.positions.txt
```

> Running ITSx on a whole voucher assembly also works, but it is slow: with tens of thousands of short scaffolds it can take many minutes per specimen. The search above narrows it to a few. The catch is that it only finds ITS that resembles the references, so for contaminants use lesson 4.
{: .prompt-tip }

In `positions.txt`, a full ITS has a start and end for both ITS1 and ITS2. Every specimen gives one full copy, on a scaffold of 6 to 9 kb that holds most of a ribosomal DNA repeat.

*P. yungensis* also has several short, partial ones. Some may be broken copies of its own rDNA, but others match nothing in the references well, which suggests a second fungus in that library.

## Compare with named sequences

```bash
for RUN in $(tail -n +2 samples.tsv | cut -f1); do
  blastn -query barcodes/${RUN}.its.fasta -db barcodes/its_ref \
    -outfmt "6 qseqid sseqid pident length qlen" -max_target_seqs 5
done | sort -k1,1 -k3,3nr | column -t
```

The best hits, shortened:

| Specimen | Best hits | Identity |
|---|---|---|
| *P. samuiensis* | *P. samuiensis* MW362272 | 100% |
| *P. heimii* | *P. heimii* OR349229 | 99.8% |
| *P. yungensis* | *P. yungensis* MK141004 | 99.3% |
| *Pluteus albostipitatus* | *Pl. albostipitatus* HM562130 | 99.7% |
| *P. subcubensis* | *P. cubensis* PX381231, then *P. subcubensis* KC669297 | 100%, then 98.7% |
| *P. mexicana* | *P. subcubensis* MH861862, then *P. mexicana* PX765473 | 99.7%, then 99.5% |

The last two need a second look:

- ***P. subcubensis*** matches *P. cubensis* perfectly. The two are very close relatives, and ITS doesn't separate them here.
- ***P. mexicana*** has a best hit named *P. subcubensis*, but the other *P. subcubensis* sequence is far away, next to *P. cubensis*. The most likely explanation is that MH861862 has the wrong name, and that your specimen is fine.

> **A top hit is not an identification.** Reference sequences can be mislabeled too. Look at several hits, prefer type material, and check the percentage *and* the length of the match. Some species also share the same ITS.
{: .prompt-warning }

## Put it in a tree

```bash
cat barcodes/*.its.fasta its_references.fasta | seqkit grep -v -r -p "Pluteus" > barcodes/its_all.fasta
mafft --localpair --maxiterate 1000 --thread 4 --adjustdirection barcodes/its_all.fasta > barcodes/its_all.aln
iqtree -s barcodes/its_all.aln -m MFP -B 1000 -bnni -T 4 --prefix barcodes/its_tree
```

The *Pluteus* sequences are left out because their ITS is too different to align with confidence. Open `barcodes/its_tree.treefile` in [FigTree](https://github.com/rambaut/figtree/releases) or [iTOL](https://itol.embl.de/), and root it on *Gymnopilus*.

The tree takes about a minute, and shows what the BLAST table hinted at. *P. subcubensis* and *P. cubensis* sit together (bootstrap 100) and are mixed. *P. mexicana* falls in a group (bootstrap 92) with *P. tampanensis*, *P. hoogshagenii*, *P. galindoi* and MH861862, the sequence labeled *P. subcubensis*. ITS places the specimen in the right group, but can't separate the species inside it.

## Protein-coding barcodes

ITS alone often can't separate close species, so the papers add **EF1α**, **RPB1** and **RPB2**. In a broken assembly, one gene may be split over several scaffolds. **exonerate** handles introns, and searches with a protein from a related species:

```bash
# EF1a, RPB1 and RPB2 proteins from Psilocybe cyanescens
curl -L "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=protein&id=ADI71893.1,AHB18799.1,AHH34099.1&rettype=fasta&retmode=text" > barcodes/loci.faa

RUN=SRR22434202
exonerate --model protein2genome \
  --query barcodes/loci.faa --target assembly/${RUN}/scaffolds.fasta \
  --bestn 1 --showalignment no --showvulgar no \
  --ryo ">%qi %ti identity=%pi query=%qab-%qae/%ql\n%tcs\n" \
  > barcodes/${RUN}.loci.txt
grep ">" barcodes/${RUN}.loci.txt
```

`%tcs` prints the coding sequence that matched, without introns, ready to align.

For *P. mexicana*, all three genes come out in one piece each:

| Gene | Scaffold | Identity | Part of the query found |
|---|---|---|---|
| EF1α | NODE_674 | 99.3% | 0–142 of 142 |
| RPB1 | NODE_883 | 84.9% | 23–190 of 190 |
| RPB2 | NODE_724 | 93.0% | 0–242 of 242 |

The queries are partial proteins, the length of the usual PCR fragments. Try the *Pluteus* library next (`SRR22434155`): its assembly is so broken that you only get pieces.

> **When the gene is in pieces.** The *Psilocybe* papers used [PathRacer](https://github.com/ablab/spades), which searches the assembly *graph* (`assembly_graph_with_scaffolds.gfa`) with a profile built from an alignment. It can join pieces that never made it into one scaffold.
{: .prompt-tip }

> **Questions**
>
> 1. Do all six labels hold up? What evidence would you want before changing a name?
> 2. Did any specimen give more than one ITS sequence? How would you tell contamination from variation within one genome?
> 3. Voucher sequences for four of these same specimens are already in GenBank: OR736218, OR736219, OR736222 and OR736257. Download them and compare with yours. How close are they?
{: .prompt-question }

## Found something new?

If your specimen matches no named species, see [Registering names]({{ '/names/' | relative_url }}) for how to publish a new one.
