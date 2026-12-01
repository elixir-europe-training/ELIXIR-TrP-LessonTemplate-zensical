# Elixir Training Lesson template

[![DOI](https://zenodo.org/badge/564252010.svg)](https://zenodo.org/badge/latestdoi/564252010)


For instruction on how to use the template, please follow this documentation: 
[https://elixir-europe-training.github.io/ELIXIR-TrP-LessonTemplateInstructions-Zensical/](https://elixir-europe-training.github.io/ELIXIR-TrP-LessonTemplateInstructions-Zensical/)


**Any issues?** Contact Geert van Geest (@GeertvanGeest) 



## If working locally

This website is generated with [Zensical](https://zensical.org), the successor to MkDocs and Material for MkDocs.

Clone this repository, then install the dependencies (a virtual environment is recommended):
```bash
pip install -r requirements.txt
```

Citations (`[@citekey]` and `\full_bibliography`) are pre-rendered into `docs_build/` before Zensical builds, since Zensical has no plugin API yet to do this itself. Always edit source files under `docs/`, never under `docs_build/` (it is regenerated every run and is not committed to git).

To build or preview the site, run the citation renderer first, then Zensical:
```bash
python scripts/render_citations.py
zensical build     # writes the static site to site/
# or
zensical serve     # preview at http://localhost:8000/
```

If you edit a citation or `references.bib` while `zensical serve` is running, stop it (Ctrl+C) and re-run both commands to pick up the change.


## Citation

Please cite as

> Geert van Geest, Elin Kronander, Jose Alejandro Romero Herrera, Nadja Žlender, & Alexia Cardona. (2023). 
> The ELIXIR Training Lesson Template - Developing Training Together (v1.0.0-alpha). Zenodo. 
> https://doi.org/10.5281/zenodo.7913092
