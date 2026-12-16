---
layout: default
title: 首页
---

<section class="hero">
  <h1>{{ site.title }}</h1>
  <p class="sub">{{ site.subtitle }}</p>
  <p>{{ site.affiliation }}{% if site.lab != "" %} · {{ site.lab }}{% endif %}。我们面向航空动力等高端装备，研究数据与机理融合的智能故障诊断方法，欢迎有志于工业人工智能的同学加入。</p>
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
