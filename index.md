---
layout: default
title: 首页
---

<section class="hero">
  <h1>{{ site.title }}</h1>
        <p>依托工业多源数据，聚焦大模型运维、智能体仿真、数字孪生诊断与自适应泛化，构建可信高效的装备智能运维体系。</p>
        <p>实验室愿景：Advancing Knowledge, Serving Society（创造知识，服务社会），欢迎同学们加入！</p>
  <a class="btn" href="{{ '/publications/' | relative_url }}">论文成果</a>
  <a class="btn ghost" href="{{ '/join/' | relative_url }}">加入我们</a>
</section>

## 研究方向

<div class="grid wide">
{% for r in site.data.research %}
  <div class="card">
    <h3>{{ r.title }}</h3>
    <p>{% for t in r.tags %}<span class="tag">{{ t }}</span>{% endfor %}</p>
    <p>{{ r.desc }}</p>
  </div>
{% endfor %}
</div>

## 最新动态

<ul class="timeline">
{% for n in site.data.news limit: 5 %}
  <li><span class="date">{{ n.date | date: "%Y-%m-%d" }}</span><span>{{ n.text }}</span></li>
{% endfor %}
</ul>
<p><a href="{{ '/news/' | relative_url }}">查看全部动态 →</a></p>
