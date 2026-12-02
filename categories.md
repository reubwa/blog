---
layout: page
title: Categories
permalink: /categories/
---

{% for category in site.categories %}
  <h3 id="{{ category[0] | slugify }}"><a href="{{ '/categories/' | relative_url }}{{ category[0] | slugify }}/">{{ category[0] }}</a></h3>
  <ul>
    {% for post in category[1] %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        <small>({{ post.date | date: "%-d %b %Y" }})</small>
      </li>
    {% endfor %}
  </ul>
{% endfor %}
