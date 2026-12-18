---
layout: default
title: 开源数据集
permalink: /datasets/
---
  


<div class="ds-list">
{% for d in site.data.datasets %}
  <div class="card ds-row">
    <div class="ds-img">
      {% if d.image and d.image != "" %}<img src="{{ d.image | relative_url }}" alt="{{ d.name }}">{% else %}<div class="ds-ph">暂无图片</div>{% endif %}
    </div>
    <div class="ds-body">
      <h3>{{ d.name }}</h3>
      <p>{% for t in d.tags %}<span class="tag">{{ t }}</span>{% endfor %}</p>
      <p>{{ d.desc }}</p>
      {% if d.note %}<p class="muted">{{ d.note }}</p>{% endif %}
      <p>{% if d.link and d.link != "" %}<a href="{{ d.link }}">访问 →</a>{% else %}<span class="muted">即将发布</span>{% endif %}</p>
    </div>
  </div>
{% endfor %}
</div>
