---
title: "Analemma ∞: A Temporal Benchmark for Geospatial Foundation Models"
collection: publications
category: preprints
permalink: /publication/2026-analemma-temporal-benchmark/
excerpt: 'A temporal benchmark of six Sentinel-2 datasets with season-long time series, built to compare geospatial foundation models under one frozen-encoder protocol. A network trained from scratch on monthly composites beats all of them but one.'
date: 2026-11-26
venue: 'arXiv preprint arXiv:2611.34240'
paperurl: 'https://arxiv.org/abs/2611.34240'
citation: 'Alex López-Cifuentes, Laura Martínez-Ferrer, Juan Ignacio Bravo Pérez-Villar. (2026). &quot;Analemma ∞: A Temporal Benchmark for Geospatial Foundation Models.&quot; <i>arXiv:2611.34240</i>.'
---

Pixel-wise temporal foundation models for Earth observation, [TESSERA](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_TESSERA_Temporal_Embeddings_of_Surface_Spectra_for_Earth_Representation_and_CVPR_2026_paper.html) among them, build each embedding from the satellite observations of a whole year. Public benchmarks serve them poorly, since most either have no temporal axis or keep only a few dates of it.

Analemma is a benchmark built for that setting. It gathers six datasets that carry every 10 m and 20 m Sentinel-2 band and time series spanning a growing season, and it covers tree genus classification, crop type classification and segmentation, forest biomass regression and canopy height regression, with sites in Germany, Austria, France, South Sudan, Finland and Malaysia. Where the source releases omitted geometry, acquisition dates or cloud masks, we completed them. The name comes from the figure-eight that the Sun traces in the sky over a year when it is observed from the same place at the same time of day.

Every model is evaluated under one frozen-encoder protocol, with a light task head on top of the embeddings, across label ratios and three seeds. The comparison takes in TESSERA, Presto, AlphaEarth, OlmoEarth, Galileo, Prithvi-EO 2.0 and RAMEN, with DINOv3 as a single-image reference and two baselines that use no pretraining.

TESSERA ranks first overall. The more striking result comes from one of those baselines. A network trained from scratch on monthly composites beats every foundation model except OlmoEarth v1.3-Base, which suggests that the temporal input explains most of the performance.

The benchmark also shows how fragile such comparisons are. Three evaluation choices that the source publications leave unstated (the split rule, the way mIoU is aggregated and the configuration of the head) move TESSERA v1 by between 7.6 and 18.6 mIoU. That is more than the 0.6 to 2.8 points separating the top two models.

The data, the evaluation harness and the leaderboard will be released publicly. Joint work with Laura Martínez-Ferrer and Juan Ignacio Bravo Pérez-Villar at Xoople.
