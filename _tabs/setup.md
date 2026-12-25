---
title: Setup
icon: fas fa-screwdriver-wrench
order: 1
---

Do this before the workshop. Installing takes about 10 minutes and downloading the reads about 5 on a fast connection.

## 1. Install mamba

Skip this if `mamba --version` already prints a version.

```bash
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash "Miniforge3-$(uname)-$(uname -m).sh"
```

Close the terminal and open it again.

> The commands were tested on Linux. On Windows, use [WSL](https://learn.microsoft.com/windows/wsl/install). On a Mac with Apple silicon some packages may be missing, so a Linux server or cluster is the safer choice.
{: .prompt-warning }

## 2. Make the workshop folder and environment

```bash
mkdir -p ~/museomics && cd ~/museomics
curl -L -O {{ site.url }}{{ site.baseurl }}/assets/files/environment.yml
curl -L -O {{ site.url }}{{ site.baseurl }}/assets/files/samples.tsv
curl -L -O {{ site.url }}{{ site.baseurl }}/assets/files/ortholog_queries.faa

mamba env create -f environment.yml
mamba activate museomics
```

Every lesson starts from `~/museomics` with the `museomics` environment active.

## 3. Download the reads

`samples.tsv` lists the six libraries. This loop downloads each one from NCBI and writes a file of forward reads and a file of reverse reads:

```bash
mkdir -p raw_data
for RUN in $(tail -n +2 samples.tsv | cut -f1); do
  prefetch --output-directory sra "$RUN"
  fasterq-dump --split-files --outdir raw_data "sra/$RUN"
done
ls -lh raw_data
```

You should see 12 files, about 13 GB in total. Delete the `sra` folder once they are there.

> Short on time or disk? *Psilocybe mexicana* (`SRR22434202`) and *Psilocybe heimii* (`SRR22434207`) are enough for lessons 2 to 5. Lesson 6 needs all six.
{: .prompt-tip }

## 4. Check that it works

```bash
fastp --version
spades.py --version
iqtree --version | head -1
```

If each prints a version, you're ready for [lesson 1]({% link _posts/2020-01-01-from-voucher-to-reads.md %}).

## Working on a cluster

The lessons show plain commands. To run one as a SLURM job, put it in a script like this and submit it with `sbatch job.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=museomics
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00

source ~/.bashrc
mamba activate museomics
cd ~/museomics

# paste the lesson's command here, and use $SLURM_CPUS_PER_TASK for the number of threads
```
