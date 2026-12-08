# ForPEAT preliminary BirdNET reports

This repository hosts public, country-specific ForPEAT BirdNET reports at
[NINAnor/forpeat_reports](https://github.com/NINAnor/forpeat_reports). The site
index links to each living lab report; results are not pooled across countries.

## What is published

The `public/` folder contains the index, self-contained country HTML reports,
ForPEAT branding assets for the index, approved aggregate CSV downloads
(species summaries, detection counts, list overlap, and phenology matrices),
and the supplied country species lists linked from each report.

The reports are preliminary and unvalidated. Review HTML and CSV outputs before
publication. Raw BirdNET tables, country RDS datasets, analysis scripts, and
coverage exports are intentionally excluded. Coverage exports can contain
recorder identifiers and source paths. Downloadable species lists are the
country-level text files intended for comparison in the reports.

The root `.gitignore` denies files by default and allowlists the site outputs,
workflow, and this README. This is a publishing guardrail, not a security
boundary: do not force-add private data, and inspect `git status` before commit.

## Updating the site

From the ForPEAT analysis project checkout:

```sh
Rscript render_reports.R
bash publish_reports.sh ../forpeat_reports
```

Stage and review the allowlisted files before committing:

```sh
git -C ../forpeat_reports add -A
git -C ../forpeat_reports status --short
git -C ../forpeat_reports diff --cached --check -- . ':(exclude)public/*.html'
```

Commit and push approved changes to `main` to trigger deployment. The workflow
publishes the contents of `public/` to the `gh-pages` branch, following the
deployment pattern used by the NINAnor data-management handbook. After its first
successful run creates that branch, configure **Settings → Pages → Build and
deployment → Source** as **Deploy from a branch**, select `gh-pages` and `/(root)`.
The site URL will be <https://ninanor.github.io/forpeat_reports/>.
