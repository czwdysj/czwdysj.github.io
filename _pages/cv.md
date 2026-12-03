---
layout: archive
title: "简历"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% if site.author.cv %}
[下载简历（PDF）]({{ site.author.cv | relative_url }})
{% endif %}

## 教育经历

教育背景待更新。

## 研究与工作经历

研究和工作经历待更新。

{% if site.publications.size > 0 %}
## 论文

<ul>
{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}
</ul>
{% endif %}

{% if site.talks.size > 0 %}
## 学术报告

<ul>
{% for post in site.talks reversed %}
  {% include archive-single-talk-cv.html %}
{% endfor %}
</ul>
{% endif %}

{% if site.teaching.size > 0 %}
## 教学

<ul>
{% for post in site.teaching reversed %}
  {% include archive-single-cv.html %}
{% endfor %}
</ul>
{% endif %}
