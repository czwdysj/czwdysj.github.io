---
layout: archive
title: "网站地图"
permalink: /sitemap/
author_profile: true
---

<ul>
{% for link in site.data.navigation.main %}
  <li><a href="{{ link.url | relative_url }}">{{ link.title }}</a></li>
{% endfor %}
</ul>

{% if site.posts.size > 0 %}
<h2>博客文章</h2>
{% for post in site.posts %}
  {% include archive-single.html %}
{% endfor %}
{% endif %}
