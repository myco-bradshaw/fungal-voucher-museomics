# Fungal Voucher Museomics

A hands-on workshop on analyzing genome data from fungarium specimens, from raw reads to species trees and gene clusters.

Site: https://myco-bradshaw.github.io/fungal-voucher-museomics/

This is a first draft. Please check the text and the numbers before you teach from it.

## Edit the site

Every push to `main` rebuilds and publishes the site, which takes a minute or two. Changes to this README alone don't trigger a build.

| To change | Edit |
|---|---|
| Home page | `index.md` |
| Lessons | `_posts/` (the dates only set the order) |
| Setup, lab protocol, registering names, data, papers | `_tabs/` |
| Files that participants download | `assets/files/` |
| Site title, links, author | `_config.yml` |

To preview it on your computer, install Ruby, then run:

```bash
bundle install
bundle exec jekyll serve
```

## What has been tested

The commands were run on six public libraries from [PRJNA904752](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA904752), listed in `assets/files/samples.tsv`, and the results shown in the lessons come from those runs. These parts have **not** been run, and the lessons say so:

- BUSCO (lesson 3)
- BlobToolKit, which needs NCBI's `nt` database (lesson 4)

The site uses the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme for Jekyll.
