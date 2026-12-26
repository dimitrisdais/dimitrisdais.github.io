---
title: "Research"
description: "Publications by Dimitris Dais on computer vision, structural damage detection and earthquake engineering."
layout: splash
permalink: /research/
---

# Research

{% comment %} A group appears only when _data/research.yml has entries of that type. {% endcomment %}
{% assign groups = "publication:Publications,whitepaper:Whitepapers,talk:Talks,presentation:Presentations" | split: "," %}
{% for group in groups %}
{% assign parts = group | split: ":" %}
{% assign entries = site.data.research | where: "type", parts[0] | sort: "year" | reverse %}
{% if entries.size > 0 %}
<h2 id="{{ parts[1] | slugify }}">{{ parts[1] }}</h2>
<ul class="research-list">
{% for entry in entries %}{% if entry.featured %}{% include research-item.html item=entry %}{% endif %}{% endfor %}
{% for entry in entries %}{% unless entry.featured %}{% include research-item.html item=entry %}{% endunless %}{% endfor %}
</ul>
{% endif %}
{% endfor %}

More on [ResearchGate](https://www.researchgate.net/profile/Dimitris-Dais).
