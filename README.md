# Geospatial Data Mining of Browsing Histories for Corroborative Investigative Leads

This repository contains source code and datasets for a geospatial data-mining method that ranks browsing-history webpages by their relevance to a crime-scene perimeter. The method is intended to prioritize investigative leads for forensic expert review, not to prove physical presence by itself.

![crime-search-area](front_figures/trace_of_evidence.png)

Illustrative example: blue marker - crime location; red marker - digital trace found in the suspect's browsing history

## Files

- [`browsing_history_crime_scene.ipynb`](browsing_history_crime_scene.ipynb) – source code
- [`dataset_crime_scene`](dataset_crime_scene) – simulated crime scenes in New York, Chicago, Houston, Los Angeles, and Phoenix
- [`dataset_forensic_web`](dataset_forensic_web) – synthetic browsing-history URLs and crawled webpage text

## Notes

Any browsing-history trace identified by the method should be interpreted as an investigative lead and independently corroborated

Data sources used in this work: [Common Crawl](https://www.commoncrawl.org) and [OpenStreetMap](https://www.openstreetmap.org)