---
title: Finding a gene cluster
lesson: 7
time: 1 hour
summary: Look for the psilocybin biosynthesis genes, and learn when absence means something.
date: 2020-01-07
---

> **Objectives**
>
> 1. Search voucher assemblies for the genes of a known cluster.
> 2. Work out gene order and orientation from scaffold positions.
> 3. Tell "not there" from "not found".
{: .prompt-info }

A voucher genome can answer questions beyond the tree. In *Psilocybe*, four core genes turn tryptophan into psilocybin, and they sit side by side: *psiD*, *psiK*, *psiM* and *psiH*. The 2024 study found **two gene orders**, one in each main clade of the genus ([Bradshaw et al. 2024](https://doi.org/10.1073/pnas.2311245121)):

| Clade | Order |
|---|---|
| I | *psiD* – *psiK* – *psiH* – *psiM* |
| II | *psiD* – *psiM* – *psiH* – *psiK* |

## Search with the known proteins

```bash
cd ~/museomics
mkdir -p cluster
# PsiD, PsiH, PsiK and PsiM from Psilocybe cubensis
curl -L "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=protein&id=P0DPA6,P0DPA7,P0DPA8,P0DPA9&rettype=fasta&retmode=text" \
  | sed -E 's/^>.*\|(PSI[A-Z])_PSICU.*/>\1/' > cluster/psi.faa
grep ">" cluster/psi.faa

tail -n +2 samples.tsv | cut -f1,2 | while read RUN NAME; do
  exonerate --model protein2genome \
    --query cluster/psi.faa --target assembly/${RUN}/scaffolds.fasta \
    --bestn 3 --percent 20 --showalignment no --showvulgar no --verbose 0 \
    --ryo "${NAME}\t%qi\t%ti\t%tab\t%tae\t%tS\t%pi\t%qal\t%ql\n"
done > cluster/hits.tsv

sort -k1,1 -k3,3 -k4,4n cluster/hits.tsv | column -t
```

The columns are specimen, gene, scaffold, start, end, strand, percent identity, amino acids matched, and protein length.

You should find that:

| Specimen | What the hits show |
|---|---|
| *P. samuiensis* | All four genes on one 15.5 kb scaffold (NODE_79), in the order *psiD*, *psiK*, *psiH*, *psiM*: **Clade I** |
| *P. mexicana* | *psiD* next to *psiK* on NODE_1502, as in Clade I. The other two are on separate scaffolds |
| *P. yungensis* | *psiD* next to *psiK* on NODE_2244, as in Clade I. The others are on separate scaffolds |
| *P. subcubensis* | *psiH* next to *psiK* on NODE_1280, as in **Clade II**. Identity to the *P. cubensis* queries is 98 to 99.8% |
| *P. heimii* | *psiD*, *psiH* and *psiK*, all in pieces. No *psiM* |
| *Pluteus albostipitatus* | Pieces of all four, each on its own scaffold, at 62 to 80% identity |

`--bestn 3` also reports weaker second hits. In *P. subcubensis*, the extra *psiD* and *psiM* hits at about 45% identity are other genes from the same families.

## Read the result with care

- **Same scaffold, close together:** the cluster is intact, and you can read its order and strands.
- **All four genes, on different scaffolds:** the genes are there, but the assembly is too broken to show their order.
- **Weak hits, around 25 to 45% identity:** probably relatives of the gene. PsiH is a cytochrome P450, and fungi have many of those.
- **No hit:** this means little until you know how complete the assembly is. Compare it with how many of the lesson 6 genes were found.

> **Absence needs evidence.** The argument that *Psilocybe fuscofulva* lacks the cluster rests on new genome assemblies in which no copy, or remnant of one, could be found at the expected places. It doesn't rest on a single failed search ([Slot et al. 2026](https://doi.org/10.64898/2025.12.30.697041), preprint).
{: .prompt-warning }

> **Questions**
>
> 1. For which specimens can you read the gene order? Which clade does each match?
> 2. *Pluteus* is not closely related to *Psilocybe*, yet its *psiD* is 80% identical to the one in *P. cubensis*. How could that happen? The 2024 paper discusses horizontal transfer of this cluster. How would you rule out contamination first? (Start by finding these scaffolds on the lesson 4 plot.)
> 3. *P. heimii* has no *psiM* hit. Is the gene missing? Use the assembly statistics from lesson 3 to argue your case.
> 4. A gene tree for *psiD* disagrees with the species tree. List three possible explanations, including one that is a mistake.
{: .prompt-question }

## Where to go next

Repeat the workshop with your own group: choose the vouchers, get permission, and use a relative's proteome as the queries in lesson 6. [Papers and methods]({{ '/papers/' | relative_url }}) lists the choices made by each study.
