# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single place that holds **two related artifacts**:

1. **Personal website** — Jekyll site published to GitHub Pages at https://carolct.github.io
2. **Resume** — LaTeX source + compiled PDF, served from the same site

Both surface the same identity, so personal info must stay in sync between them (see "Keeping info in sync" below).

## Resume workflow

The current General resume is maintained in the parent job-search workspace. Its authoritative source is `../resume/2026.11/Chiao-Tung_Chan_General_Robotics_Engineer_CV.tex`, and its verified output is `../output/pdf/Chiao_Tung_Chan_CV_General_Robotics_Engineer.pdf`. Check `../resume/2026.11/00_General資料索引.md` for the latest source and validation records before publishing.

When publishing an approved General revision:

1. Copy the verified PDF to `resume/Chiao_Tung_Chan_CV_General_Robotics_Engineer.pdf`. This is the canonical public download linked by `author.resume` in `_config.yml` and the download link in `_pages/about.md`.
2. Copy the same bytes to `resume/Chiao-Tung Chan_Resume.pdf` for compatibility with previously shared URLs. This is an alias of the current PDF, not a separate resume version.
3. Both public PDFs are explicitly allowed by `.gitignore`. Keep historical sources and PDFs in the parent workspace, outside the published site.
4. After deployment, download both public URLs and compare SHA-256 with the authoritative PDF.

## Keeping info in sync

Any change to personal info (title, affiliation, location, education dates, links, email, etc.) must land in **both**:

- The **authoritative General resume** in the parent workspace and both public PDF copies
- The **website** — typically `_config.yml` (`author:` block) and `_pages/about.md`

After a sync edit, skim both to confirm no field drifted (e.g. job title in `_config.yml` matching the resume header).
