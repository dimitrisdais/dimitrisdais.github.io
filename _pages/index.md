---
title: "Dimitris Dais, PhD"
layout: splash
permalink: /
---

<div class="intro">
<img class="intro__photo" src="/assets/images/dimitris-dais.jpg" alt="Dimitris Dais" width="180" height="180">
<div markdown="1">

# Dimitris Dais, PhD

AI Solution Architecture & Engineering \| GenAI & Agentic AI \| PhD, MSc, MEng
{: .intro__text}

- 10 years of experience across the AI lifecycle: solution design, development, evaluation, delivery & adoption
- Deep technical expertise paired with stakeholder advisory, responsible AI & user enablement
- Proven track record in AI innovation across industry and academia (PhD, 10+ papers, 700+ citations)
- Goal-oriented and determined, naturally connecting with others, building relationships and achieving results

{% include profile-links.html %}

</div>
</div>

## Selected projects

{% assign featured = site.projects | where: "featured", true | sort: "date" | reverse %}
<div class="cards">
{% for project in featured limit: 6 %}{% include card.html item=project heading="h3" %}{% endfor %}
</div>

[All projects](/projects/)
{: .more}

## Latest stories

<div class="cards">
{% for post in site.posts limit: 3 %}{% include card.html item=post heading="h3" %}{% endfor %}
</div>

[All stories](/stories/)
{: .more}
