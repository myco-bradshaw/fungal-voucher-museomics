---
title: From genomes to a species tree
lesson: 6
time: 2 hours
summary: Extract single-copy genes with exonerate, align them, and build gene and species trees.
date: 2020-01-06
---

> **Objectives**
>
> 1. Collect the same genes from every specimen.
> 2. Decide which genes and specimens are complete enough to use.
> 3. Build a species tree in two ways, and compare them.
{: .prompt-info }

The published trees used 2,983 genes (*Psilocybe*) and 1,461 after filtering (Boletaceae). We use 50, so that it runs during a session. The steps are the same.

## 1. Extract the genes

`ortholog_queries.faa` holds 50 proteins from *Galerina marginata*, the relative that supplied the queries in the *Psilocybe* study. We picked genes with one clear match in the workshop assemblies. That's fine for practice. For research, start from a set chosen without looking at your own data, such as BUSCO genes.

```bash
cd ~/museomics
mkdir -p genes/hits
tail -n +2 samples.tsv | cut -f1,2 | while read RUN NAME; do
  for CHUNK in 1 2 3 4 5; do
    exonerate --model protein2genome --verbose 0 \
      --query ortholog_queries.faa --target assembly/${RUN}/scaffolds.fasta \
      --querychunkid ${CHUNK} --querychunktotal 5 \
      --bestn 1 --percent 20 --showalignment no --showvulgar no \
      --ryo ">%qi|${NAME}|%qal|%ql\n%tcs\n"
  done | seqkit seq > genes/hits/${NAME}.fasta
done
```

This takes about half an hour for all six. The chunks split the queries into five batches, because one run with all of them needs several GB of memory.

`--bestn 1` keeps the best match for each gene, and `--percent 20` drops very weak ones.

> **A best hit isn't proof of orthology.** If the true gene is missing, exonerate may return a related copy. Using known single-copy genes limits the risk, and strange gene trees reveal the rest.
{: .prompt-warning }

## 2. Filter by completeness

Keep a sequence if it covers at least half of the query protein, and keep a gene if at least five of the six specimens have it:

```bash
mkdir -p genes/fasta
cat genes/hits/*.fasta | seqkit fx2tab | awk -F'\t' '
  { split($1, h, "|"); if (h[3] / h[4] >= 0.5 && !seen[h[1] h[2]]++) { n[h[1]]++; rows[h[1]] = rows[h[1]] ">" h[2] "\n" $2 "\n" } }
  END { for (g in n) if (n[g] >= 5) printf "%s", rows[g] > ("genes/fasta/" g ".fasta") }'

ls genes/fasta | wc -l                                  # genes kept
cat genes/fasta/*.fasta | grep ">" | sort | uniq -c     # genes per specimen
```

You should keep 45 genes:

| Specimen | Genes, out of 45 |
|---|---|
| *P. mexicana*, *P. subcubensis*, *P. yungensis* | 45 |
| *P. samuiensis* | 44 |
| *P. heimii* | 40 |
| *Pluteus albostipitatus* | 23 |

exonerate found something for 40 of the 50 genes in *Pluteus*, but only 23 were at least half complete. That's what an N50 of 684 bp does.

Report both numbers in your methods. The Boletaceae study, for example, kept genes found in at least 75% of taxa and dropped specimens with fewer than 20% of the genes.

## 3. Align, and build a tree for each gene

```bash
mkdir -p genes/aln genes/trees
for F in genes/fasta/*.fasta; do
  G=$(basename "$F" .fasta)
  mafft --quiet --localpair --maxiterate 1000 --thread 4 "$F" > genes/aln/${G}.fasta
done

iqtree -S genes/aln -m MFP -B 1000 -bnni -T 4 --prefix genes/trees/gene_trees
```

`-S` builds a separate tree for every alignment in the folder.

## 4. Species tree from the gene trees

**ASTRAL** (here version IV, from the ASTER package) finds the species tree that agrees with the most four-species groupings in the gene trees. It allows for real disagreement between genes, such as incomplete lineage sorting. The numbers at the nodes are local posterior probabilities, from 0 to 1.

```bash
astral4 --root Pluteus_albostipitatus \
  -o genes/trees/astral.tree genes/trees/gene_trees.treefile
cat genes/trees/astral.tree
```

## 5. Species tree from all genes together

```bash
iqtree -p genes/aln -m MFP -B 1000 -bnni -T 4 -o Pluteus_albostipitatus --prefix genes/trees/concat
cat genes/trees/concat.treefile
```

`-p` joins the alignments and gives each gene its own model, with branch lengths shared up to a scaling factor.

## 6. How many genes agree?

Bootstrap values are nearly always 100 with this much data, even at nodes where the genes disagree. **Concordance factors** give the percentage of genes and sites that support each branch:

```bash
iqtree -t genes/trees/concat.treefile --gcf genes/trees/gene_trees.treefile \
  -p genes/aln --scf 100 -T 4 --prefix genes/trees/concord
cat genes/trees/concord.cf.tree
```

Each branch is labeled `bootstrap/gene concordance/site concordance`.

Both methods give the same tree. The labels here are bootstrap/gene concordance/site concordance:

```text
┌──────────────────────────────── Pluteus albostipitatus (outgroup)
│
┤  ┌───────────────────────────── Psilocybe subcubensis
└──┤
   │                ┌──────────── Psilocybe yungensis
   │            ┌───┤ 100/97.5/85.4
   │            │   └──────────── Psilocybe heimii
   └────────────┤ 100/78.3/53.7
                │   ┌──────────── Psilocybe mexicana
                └───┤ 100/50/39.2
                    └──────────── Psilocybe samuiensis
```

All three bootstrap values are 100, but look at *P. mexicana* + *P. samuiensis*. Only **half** the gene trees have that pair. ASTRAL still gives it 0.98, because the other two arrangements are each less common (about 23% and 25%), as you'd expect from incomplete lineage sorting. Always report concordance next to bootstrap.

The split between *P. subcubensis* and the rest is the split between the two main clades of the genus. You'll see it again in the next lesson.

> **Questions**
>
> 1. Which branch has the lowest gene concordance? What could cause that, besides real biology? (Think about short, incomplete genes.)
> 2. *Pluteus* has the fewest genes and the longest branch. Are those two things connected? Give a reason for each.
> 3. *Pluteus* is a distant outgroup. Which published genomes would make better ones?
> 4. Add another specimen from [PRJNA904752](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA904752) and run the steps again.
{: .prompt-question }

## Going further

To put dates on a tree, the *Psilocybe* study picked the 100 most clock-like genes with [SortaDate](https://github.com/FePhyFoFum/SortaDate), then used RelTime in MEGA. The later *P. cubensis* study used BEAST2 on three genes.
