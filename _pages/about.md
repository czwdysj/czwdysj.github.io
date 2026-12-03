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

<div class="profile-history">
{% for entry in site.data.education %}
  <article class="profile-history__entry">
    <div class="profile-history__heading">
      <h3>{{ entry.school | escape }}</h3>
      <p class="profile-history__subtitle">{{ entry.degree | escape }}</p>
      <p class="profile-history__dates">{{ entry.dates | escape }}</p>
    </div>
    <ul class="profile-history__details">
      {% for detail in entry.details %}
      <li>{{ detail | escape }}</li>
      {% endfor %}
    </ul>
  </article>
{% endfor %}
</div>

## 实习经历

<div class="profile-history">
  <article class="profile-history__entry">
    <div class="profile-history__heading">
      <h3>sunmmio</h3>
      <p class="profile-history__subtitle">AI Infra 卓越实习生</p>
    </div>
  </article>
</div>
