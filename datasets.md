---
layout: default
title: 开源数据集与代码
permalink: /datasets/
---

我们将尽可能开源数据、代码与评测基准，以促进方法的可复现与公平比较。{% if site.github != "" %}更多仓库见 [课题组 GitHub]({{ site.github }})。{% endif %}

<div class="grid wide" style="margin-top:18px">
{% for d in site.data.datasets %}
  <div class="card">
    <h3>{{ d.name }}</h3>
    <p>{% for t in d.tags %}<span class="tag">{{ t }}</span>{% endfor %}</p>
    <p>{{ d.desc }}</p>
    {% if d.note %}<p class="muted">{{ d.note }}</p>{% endif %}
    <p>{% if d.link != "" %}<a href="{{ d.link }}">访问 →</a>{% else %}<span class="muted">即将发布</span>{% endif %}</p>
  </div>
{% endfor %}
</div>
