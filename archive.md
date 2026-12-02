---
layout: page
title: Archive
---
{% assign tags = site.tags | sort %}
<ul class="post-list">
  {% for tag in tags %}
  <li>
    <a href="{{ '/tags/' | relative_url }}{{ tag[0] | slugify }}/">{{ tag[0] }}</a>
    <small>({{ tag[1] | size }})</small>
  </li>
  {% endfor %}
</ul>
