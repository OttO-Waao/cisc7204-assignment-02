# CISC7204 Assignment 02 — Data Visualization

**Ren Xuzhi (MC663557) · University of Macau · Data Science and Data Visualization**

Five modules of visualisation work: from pandas exploration and Matplotlib line plots, through area, bar, pie, box, scatter and bubble charts, to waffle charts, word clouds, regression plots, Folium maps, Plotly interactive figures and Dash dashboards. The final lab turns the automobile-sales data into a small visual report.

The lab notebooks are the course's IBM Skills Network templates; the answers and the written interpretation are mine.

## Where to look first

| Notebook | What it does |
|---|---|
| [`Module 05/CISC7204 Assgn02 Module 05FinalProjLab01 MC663557RENXUZHI.ipynb`](Module%2005/CISC7204%20Assgn02%20Module%2005FinalProjLab01%20MC663557RENXUZHI.ipynb) | Automobile-sales visualisations with Matplotlib, Seaborn and Folium |
| [`Module 05/CISC7204 Assgn02 Module 05 PracticeProjLab01 MC663557RENXUZHI.ipynb`](Module%2005/CISC7204%20Assgn02%20Module%2005%20PracticeProjLab01%20MC663557RENXUZHI.ipynb) | Wildfire activity in Australia: time series, regional comparison, Folium map |

GitHub renders the notebooks with their stored outputs, so the charts appear without running anything.

![Module 05 final lab — automobile sales output](Module%2005/CISC7204%20Assgn02%20Module%2005Final%20-%20Lab02%20MC663557RENXUZHI_1.png)

*One of the submitted output screenshots from the Module 05 final lab (automobile sales).*

## What each module covers

| Module | Labs | Skills exercised |
|---|---|---|
| 01 | Dataset preprocessing and exploring with pandas; Matplotlib line plots | DataFrame inspection, trend lines, axis labels, legends |
| 02 | Area plots, histograms, bar charts; pie, box, scatter and bubble plots; plotting directly with Matplotlib | Choosing the right chart, comparing distributions, encoding a third variable |
| 03 | Waffle charts, word clouds, regression plots; maps with Folium | Part-to-whole display, text frequency, trend lines with confidence bands, choropleths |
| 04 | Plotly basics; Dash core components; interactivity and callbacks; flight-delay dashboard | Interactive figures, layout, callbacks, dashboard composition |
| 05 | Practice project (Australian wildfires) + final project (automobile sales) | End-to-end visual analysis: question → chart choice → annotation → conclusion |

## A note on Module 04

The Plotly notebook (`Module 04 - Lab01`) is stored **with its outputs cleared**. Embeds of the interactive figures inflated that single file to about 150 MB, which is over GitHub's limit. The rendered charts for that lab are kept as the seven screenshots `Module 04 ... Q#1.png` to `Q#7.png`.

For Module 04 Labs 02–04 (Dash components, callbacks, the flight-delay dashboard), this repository keeps the submitted screenshots rather than the notebooks, because those labs were completed in the Dash browser environment.

## Data

`world_countries.json` and `us-states.json` are bundled for the map labs. The tabular datasets are read in the notebooks from the course-hosted URLs given in each setup cell, so the notebooks are self-contained apart from an internet connection.

## Outputs

Every module folder keeps the submitted screenshots, named:

```
CISC7204 Assgn02 Module 0X - Lab0Y MC663557RENXUZHI_n.png
Module 0X Lab0Y_Qn.png
```

They are the exact evidence submitted on Moodle.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

As in Assignment 01, a few setup cells use `piplite` inside the Skills Network lab environment; skip those cells locally — `requirements.txt` covers what the analyses need.

## Notes and limits

- The visualisations answer teaching questions on prepared datasets, so the emphasis is on chart choice, labelling and honest scales rather than on novel findings.
- Folium and Dash output is interactive and does not survive a static notebook export; the screenshots are the durable record.
