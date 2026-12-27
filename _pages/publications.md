---
layout: single
title: "Publications"
permalink: /publications/
author_profile: true
---

Selected journal and conference papers. For a full list, see [Google Scholar](https://scholar.google.com/citations?user=Unl9W2IAAAAJ&hl=en){:target="_blank" rel="noopener"}.

{% comment %} Lists every file in _publications with "selected: true", newest first, grouped by year. {% endcomment %}
{% assign papers = site.publications | where: "selected", true | sort: "date" | reverse %}
{% assign current_year = "" %}
{% for paper in papers %}
{% assign year = paper.date | date: "%Y" %}
{% if year != current_year %}
{% unless forloop.first %}</ul>{% endunless %}
<h2>{{ year }}</h2>
<ul class="pub-list">
{% assign current_year = year %}
{% endif %}
<li>
<a class="pub-list__title" href="{{ paper.paperurl }}">{{ paper.title }}</a>
<span>{{ paper.authors | markdownify | remove: "<p>" | remove: "</p>" | strip }}</span>
<em>{{ paper.venue }}</em>{% if paper.details != "" %}, {{ paper.details }}{% endif %}, {{ year }}
</li>
{% if forloop.last %}</ul>{% endif %}
{% endfor %}
