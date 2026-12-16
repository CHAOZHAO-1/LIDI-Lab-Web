---
layout: default
title: 新闻动态
permalink: /news/
---

<ul class="timeline">
{% for n in site.data.news %}
  <li><span class="date">{{ n.date | date: "%Y-%m-%d" }}</span><span>{{ n.text }}</span></li>
{% endfor %}
</ul>
