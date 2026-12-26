---
title: "Earthquake Data with ObsPy and Python"
excerpt: "Download and process earthquake data with ObsPy and Python."
date: 2020-04-26
header:
  teaser: /assets/projects/obspy-tutorial/teaser.jpg
  teaser_alt: "Map of earthquakes coloured by magnitude, next to a seismic record before and after filtering"
topic: "Earthquake Engineering"
toc: false
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/obspy_tutorial
  - label: "Video tutorial"
    url: https://youtu.be/PjoLMIsYNzA
  - label: "Paper"
    url: https://doi.org/10.1007/s10518-018-0517-3
---

Code to use ObsPy to search for earthquake events, download them, process them and plot them on the map.

{% include video id="PjoLMIsYNzA" provider="youtube" %}

- **Find events:** get earthquake events in the Netherlands from 2010 to 2020, store them in an Excel file and plot them on a map.
- **Download records:** download the seismic records of a chosen event.
- **Process data:** remove the instrumental response, filter the data and plot the result for each channel of a station.

![Map of earthquakes in the Groningen area, coloured by magnitude](/assets/projects/obspy-tutorial/events-map.webp)

![A seismic record before and after filtering](/assets/projects/obspy-tutorial/processed-record.webp)

The code was used to download and process seismic records for the paper linked above.
