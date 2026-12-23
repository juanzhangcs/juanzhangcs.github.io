---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

For a full list, see [Google Scholar](https://scholar.google.com/citations?user=Unl9W2IAAAAJ&hl=en).
{% include base_path %}

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
