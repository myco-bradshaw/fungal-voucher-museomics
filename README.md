# Fungal Voucher Museomics

A hands-on workshop on analyzing genome data from fungarium specimens, from raw reads to species trees and gene clusters.

Site: https://myco-bradshaw.github.io/fungal-voucher-museomics/ (live once GitHub Pages is turned on, see below)

This is a first draft. Please check the text and the numbers before you teach from it.

## Turn the site on

1. **Settings > General > Danger Zone > Change visibility**: make the repository public. On GitHub's free plan, Pages needs a public repository.
2. **Settings > Pages > Build and deployment > Source**: choose **GitHub Actions**.
3. **Actions > Build and Deploy > Run workflow**.

After that, every push to `main` updates the site.

The setup and barcode lessons download files from the live site, so those commands work only once it's on.

## Edit the site

| To change | Edit |
|---|---|
| Home page | `index.md` |
| Lessons | `_posts/` (the dates only set the order) |
| Setup, data, papers | `_tabs/` |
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
