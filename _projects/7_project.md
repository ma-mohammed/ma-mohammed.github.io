---
layout: page
title: "LANE: Bike Networks of 12,066 US Cities and Towns"
description: "2026 · A national dashboard of traffic stress, connectivity, and optimized bike lines for US cities and towns of 1,000+ residents"
img: assets/img/dashboard_lane.jpg
importance: 1.5
category: work
---

## Overview

LANE (Low-stress Access Network Explorer) maps how comfortable it is to ride a bike on every street of 12,066 US cities and towns with 1,000 or more residents, from the largest cities to small towns (towns under 2,500 residents are still being added). It is the national-scale companion to my [schematic bicycle map research](/projects/4_project.html): the same pipeline that rates each street and picks a few transit-style bike lines for one region, run for the whole country.

**Live dashboard:** [lane.narslab.org](https://lane.narslab.org)

## What It Shows

- **Every street rated by level of traffic stress** (LTS 1, suitable for children, to LTS 4, experienced riders only) from OpenStreetMap: 132 million street segments and about 1.8 million km of bikeable network
- **A report for every place:** how much of the network is low-stress, how many disconnected low-stress "islands" it breaks into, the ten gaps whose fix would connect the most people, bike paths near homes, and rankings against other US places
- **Census and health context** for about 223 million residents, weighted by where each tract's people actually live, so equity questions (are poorer neighborhoods less comfortable to ride?) can be asked place by place
- **Bike lines picked by optimization** for 5,735 places: a mixed-integer program (Gurobi) selects a few connected, mostly low-stress routes through each place's streets, like a transit network for bikes
- **Patterns across places:** bicyclists killed (NHTSA FARS 2020–2024) by street stress, bike commuting potential for short commutes (with an e-bike scenario), bike lanes and paths mapped since 2010, and published county bike maps

## Technical Stack

- **Data pipeline:** Python (OSMnx, GeoPandas) builds each place's network from OpenStreetMap, Census TIGER, ACS, LODES, CDC PLACES, and HPMS data into GeoParquet; DuckDB summarizes it
- **Server:** FastAPI with DuckDB; per-place maps built ahead of time, national vector tiles (tippecanoe)
- **Frontend:** MapLibre GL and deck.gl for maps, Plotly for charts, plain JavaScript modules

## Collaborators

Built at NARSLab, UMass Amherst, with Prof. Jimi Oke (PI). Street data © OpenStreetMap contributors.
