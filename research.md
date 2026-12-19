---
layout: default
title: 研究方向
permalink: /research/
---

<div class="rs-list">
{% for r in site.data.research %}
  {% assign flip = forloop.index | modulo: 2 %}
  <div class="rs-row{% if flip == 0 %} rs-reverse{% endif %}">
    <div class="rs-img">
      {% if r.image and r.image != "" %}<img src="{{ r.image | relative_url }}" alt="{{ r.title }}">{% else %}<div class="rs-ph">{{ forloop.index }}</div>{% endif %}
    </div>
    <div class="rs-body">
      <div class="rs-num">0{{ forloop.index }}</div>
      <h3>{{ r.title }}</h3>
      <p>{% for t in r.tags %}<span class="tag">{{ t }}</span>{% endfor %}</p>
      <p>{{ r.desc }}</p>
    </div>
  </div>
{% endfor %}
</div>
