---
layout: default
title: 新闻动态
permalink: /news/
---

<ul class="timeline news-list">
{% for n in site.data.news %}
  <li>
    <span class="date">{{ n.date | date: "%Y-%m-%d" }}</span>
    <span class="news-text">{{ n.text }}</span>
    {% if n.image %}
    {% assign src = '/assets/news/' | append: n.image | relative_url %}
    <a class="news-photo" href="{{ src }}" target="_blank"><img src="{{ src }}" alt="新闻照片" loading="lazy"></a>
    {% endif %}
  </li>
{% endfor %}
</ul>
