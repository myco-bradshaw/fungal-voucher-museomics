---
layout: home
title: Fungal Voucher Museomics
---

Analyze genome sequence data from dried fungal specimens: from raw reads to a species tree.

Fungaria hold hundreds of years of collections, including the type specimens that fix what a name means. Many species are known from only one or a few of them. This workshop shows how to turn shotgun reads from those specimens into data you can trust, using real libraries from five *Psilocybe* vouchers and one *Pluteus*, collected between 1949 and 2001.

## The workflow

<div class="steps">
{% assign lessons = site.posts | reverse %}
{% for l in lessons %}<a href="{{ l.url | relative_url }}"><strong>{{ l.lesson }}. {{ l.title }}</strong><span>{{ l.summary }}</span></a>
{% endfor %}</div>

## Before you start

- **You need:** basic comfort with a Unix command line, and a computer with at least 4 cores, 16 GB of memory and 60 GB of free disk. A cluster account works too.
- **You don't need:** museum material or a sequencing budget. All the reads are public. When you're ready for your own specimens, use the [lab protocol]({{ '/lab/' | relative_url }}).
- **Start with [Setup]({{ '/setup/' | relative_url }})**, then read about [the specimens]({{ '/data/' | relative_url }}) you'll be working on.

## Where the methods come from

The steps follow published fungal museomics studies, mainly the genus-wide *Psilocybe* phylogeny ([Bradshaw et al. 2024](https://doi.org/10.1073/pnas.2311245121)) and the methods assessment at Kew's fungarium ([Varga et al. 2025](https://doi.org/10.1111/nph.70472)). [Papers and methods]({{ '/papers/' | relative_url }}) compares the choices made in each study.
