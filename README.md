---
title: "Socrata Open Datasets (No Data: Source Gone)"
description: "Holds no data: the scraper targeted Socrata's demo portal, which now redirects to a login page, and no data was ever captured. Socrata-hosted data still lives on each publisher's own portal. The old scraper is kept for reference."
---

<a className="gh-badge" href="https://datahub.io/core/socrata-opendata"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

**This repository holds no data: its source is gone.** The scraper targeted Socrata's demo portal, opendata.socrata.com, which now redirects to a login page, and every CSV under `datasets/` is empty (0 bytes); no data was ever captured. Socrata-hosted data still lives on each publisher's own portal (for example [NYC Open Data](https://opendata.cityofnewyork.us/)). The scheduled refresh is switched off; the code is kept for reference.

# Socrata open datasets

## Data

In `datasets` directory over 350 datasets are located.

## Preparation

This script should be run using Python 3.

Scripts are in directory `scripts`

`scripts/main.py`

Running `main.py` should update the whole dataset.

Those datasets are scraped from [Socrata-opendata](https://opendata.socrata.com/)