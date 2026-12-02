---
layout: page
title: Archive
---

{% for tag in site.tags %}
  <h3 id="{{ tag[0] | slugify }}"><a href="{{ '/tags/' | relative_url }}{{ tag[0] | slugify }}/">{{ tag[0] }}</a></h3>
  <ul>
    {% for post in tag[1] %}
      <li><a href="{{ post.url | relative_url }}">{{ post.date | date: "%-d %b %Y" }} - {{ post.title }}</a></li>
    {% endfor %}
  </ul>
{% endfor %}
