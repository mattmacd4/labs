# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a collection of R Markdown (`.Rmd`) lab notebooks for a HarvardX genomics data analysis course series (PH525.x on edX). The repository contains teaching materials organized across 8 courses, companion R scripts, and a build system for rendering the labs.

## Course Structure

Each `courseN/` directory corresponds to one course in the series:

- **course1** – Statistics and R for the Life Sciences (t-tests, CLT, EDA, dplyr)
- **course2** – Linear Models and Matrix Algebra (regression, matrix operations, contrasts)
- **course3** – Advanced Statistics (high-throughput inference, clustering, PCA/SVD, cross-validation)
- **course4** – Introduction to Bioconductor (microarray/NGS pipelines, limma, normalization, gene sets)
- **course5** – RNA-seq case study
- **course6** – Variant discovery and genotyping (SNP analysis)
- **course7** – ChIP-seq analysis
- **course8** – DNA methylation analysis (minfi, epiviz)

`Rscripts/` holds standalone `.R` scripts used for generating data or running supplementary analyses referenced in labs.

## Rmd File Convention

Every `.Rmd` lab must begin with the preamble shown in `example.Rmd`:

```rmd
---
title: "This is the title"
layout: page
---

```{r options, echo=FALSE}
library(knitr)
opts_chunk$set(fig.path=paste0("figure/", sub("(.*).Rmd","\\1",basename(knitr:::knit_concord$get('infile'))), "-"))
```
```

- Math: use `$$...$$` for display equations, `$...$` for inline math.
- HTML anchors (`<a name="..."></a>`) are used to create deep-link targets within rendered pages.
- Footnotes sections must be headed `## Footnotes` — `footnotes.R` extracts them to build the aggregated `footnotes.md`.

## Build System

The `makefile` knits `.Rmd` → `.md` using knitr for courses 1–4 only:

```bash
# Build all courses (1-4) and footnotes
make all

# Build a single course
make course1

# Render a single Rmd file manually (run from within its directory)
Rscript -e 'library(knitr); knit("filename.Rmd")'

# Regenerate footnotes.md
Rscript footnotes.R
```

Generated files (`.md`, `.html`, figure directories, `.RData`, data files) are all git-ignored. Only `.Rmd` and `.R` source files are tracked.

## Key Dependencies

Install packages per-course using the scripts referenced at the top of each lab. `packages.R` is outdated (2014) — do not use it as a reference. The core dependencies are:

- **CRAN**: `knitr`, `dplyr`, `matrixStats`, `RColorBrewer`, `gplots`, `MASS`, `caret`, `UsingR`
- **Bioconductor**: `Biobase`, `GenomicRanges`, `limma`, `genefilter`, `GEOquery`, `affy`, `oligo`, `sva`, `DESeq2`, `minfi`, `Rsamtools`, `GenomicAlignments`
- **GitHub**: `rafalib` (`ririzarr/rafalib`), `dagdata` (`genomicsclass/dagdata`)
