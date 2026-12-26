---
title: "Stories"
description: "Articles by Dimitris Dais on agentic AI, large language models, generative AI and computer vision."
layout: splash
permalink: /stories/
---

# Stories

{% assign topics = site.categories | sort %}
<p class="topics">Topics:
{% for topic in topics %}<a href="/topics/#{{ topic[0] | slugify }}">{{ topic[0] }}</a> {% endfor %}
<a href="/tags/">All tags</a>
</p>

<div class="cards">
{% for post in site.posts %}{% include card.html item=post %}{% endfor %}
</div>
