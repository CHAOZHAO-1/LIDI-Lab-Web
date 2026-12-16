---
layout: default
title: 研究方向
permalink: /research/
---

{% for r in site.data.research %}
<div class="card" style="margin-bottom:18px">
  <h3>{{ forloop.index }}. {{ r.title }}</h3>
  <p>{% for t in r.tags %}<span class="tag">{{ t }}</span>{% endfor %}</p>
  <p>{{ r.desc }}</p>
</div>
{% endfor %}
