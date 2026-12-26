---
title: "Projects"
description: "Open-source projects and experiments by Dimitris Dais in agentic AI, generative AI and computer vision."
layout: splash
permalink: /projects/
---

# Projects

{% assign projects = site.projects | sort: "date" | reverse %}
<div class="cards">
{% for project in projects %}{% include card.html item=project %}{% endfor %}
</div>
