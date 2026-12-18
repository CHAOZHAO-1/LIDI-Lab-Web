---
layout: default
title: 学术成果
permalink: /publications/
---

## 论文成果

{% if site.data.publications.size > 0 %}
{% assign by_year = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for y in by_year %}
### {{ y.name }}
<ol class="pubs" reversed>
{% for p in y.items %}
  <li>
    <div>{{ p.authors | markdownify | remove: "<p>" | remove: "</p>" }}. <strong>{{ p.title }}</strong>. <span class="venue">{{ p.venue }}</span></div>
    {% if p.links %}<div class="links">{% for l in p.links %}{% if l.url != "" %}<a href="{{ l.url }}">[{{ l.name }}]</a>{% endif %}{% endfor %}</div>{% endif %}
  </li>
{% endfor %}
</ol>
{% endfor %}
{% else %}
<p class="notice">论文列表持续更新中。在 <code>_data/publications.yml</code> 中添加条目即可自动显示。</p>
{% endif %}

## 专利成果

{% if site.data.patents.size > 0 %}
{% assign pats = site.data.patents | sort: "date" | reverse %}
<ol class="pubs">
{% for p in pats %}
  <li>{{ p.inventors | markdownify | remove: "<p>" | remove: "</p>" }}. <strong>{{ p.title }}</strong>. {{ p.country }}专利, {{ p.date }}, {{ p.number }}</li>
{% endfor %}
</ol>
{% else %}
<p class="notice">专利列表持续更新中。在 <code>_data/patents.yml</code> 中添加条目即可自动显示。</p>
{% endif %}
