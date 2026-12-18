---
layout: default
title: 开源数据集
permalink: /datasets/
---
  
<p style="font-size: 20px; line-height: 1.9; color: #1f4e8c; font-weight: 500;">我们尽可能开放共享数据、代码与评测基准，以提升研究的可复现性，促进方法间的公平比较，并为相关领域研究者开展科研工作提供支持。</p>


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
