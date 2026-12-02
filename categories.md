---
layout: page
title: Categories
permalink: /categories/
---

{% for category in site.categories %}
  <h3 id="{{ category[0] | slugify }}">{{ category[0] }}</h3>
  <ul>
    {% for post in category[1] %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        <small>({{ post.date | date: site.date_format }})</small>
      </li>
    {% endfor %}
  </ul>
{% endfor %}
