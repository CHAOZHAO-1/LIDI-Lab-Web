---
layout: default
title: 团队成员
permalink: /members/
---

{% for g in site.data.members %}
{% if g.people.size > 0 %}
## {{ g.group }}

{% if g.leader %}
{% for m in g.people %}
<div class="card leader">
  {% if m.photo != "" %}<img src="{{ m.photo | relative_url }}" alt="{{ m.name }}">{% else %}<div class="avatar">{{ m.name | slice: 0 }}</div>{% endif %}
  <div>
    <h3 style="margin:0">{{ m.name }} <span class="muted">{{ m.role }}</span></h3>
    <ul>{% for b in m.bio %}<li>{{ b }}</li>{% endfor %}</ul>
    <p class="muted">{% if m.email %}Email: {{ m.email }}{% endif %}{% if m.homepage != "" %} · <a href="{{ m.homepage }}">个人主页</a>{% endif %}</p>
  </div>
</div>
{% endfor %}
{% else %}
<div class="grid">
{% for m in g.people %}
  <div class="card member">
    {% if m.photo and m.photo != "" %}<img src="{{ m.photo | relative_url }}" alt="{{ m.name }}">{% else %}<div class="avatar">{{ m.name | slice: 0 }}</div>{% endif %}
    <div class="name">{{ m.name }}</div>
    <div class="role">{{ m.role }}</div>
    {% if m.research %}<p>{{ m.research }}</p>{% endif %}
    {% if m.destination %}<p>{{ m.destination }}</p>{% endif %}
    {% if m.email and m.email != "" %}<p class="muted">{{ m.email }}</p>{% endif %}
  </div>
{% endfor %}
</div>
{% endif %}
{% endif %}
{% endfor %}
