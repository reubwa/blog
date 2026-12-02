---
layout: page
title: Categories
permalink: /categories/
---
{% assign categories = site.categories | sort %}
<ul class="post-list">
  {% for category in categories %}
  <li>
    <a href="{{ '/categories/' | relative_url }}{{ category[0] | slugify }}/">{{ category[0] }}</a>
    <small>({{ category[1] | size }})</small>
  </li>
  {% endfor %}
</ul>
