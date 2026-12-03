---
permalink: /
title: "网站简介"
author_profile: true
redirect_from:
  - /about/
  - /about.html
  - /cv/
  - /resume
  - /portfolio/
---

**Welcome to my website!**

北航在读电子信息研究生 关注ai infra领域  这是我的技术博客网站 欢迎交流讨论

## 教育背景

<div class="education">
{% for entry in site.data.education %}
  <div class="education__entry">
    <div class="education__heading">
      <h3 class="education__school">{{ entry.school | escape }}</h3>
      <p class="education__degree">{{ entry.degree | escape }}</p>
      <p class="education__dates">{{ entry.dates | escape }}</p>
    </div>
    <ul class="education__details">
      {% for detail in entry.details %}
      <li>{{ detail | escape }}</li>
      {% endfor %}
    </ul>
  </div>
{% endfor %}
</div>

## 实习经历

待补充。

## 项目经历

待补充。

## 竞赛经历

待补充。
