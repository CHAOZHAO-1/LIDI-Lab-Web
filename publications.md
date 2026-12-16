---
layout: default
title: 论文成果
permalink: /publications/
---

{% if site.data.publications.size > 0 %}
{% assign by_year = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for y in by_year %}
## {{ y.name }}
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
<p class="notice">成果列表持续更新中。在 <code>_data/publications.yml</code> 中添加条目即可自动显示。</p>
{% endif %}
