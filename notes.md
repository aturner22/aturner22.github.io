---
title: Notes
---
{% assign notes = site.notes | sort: "date" | reverse %}
{%- for n in notes %}
<h3><a href="{{ n.url }}">{{ n.title | smartify }}</a> <span class="date">{{ n.date | date: "%b %Y" }}</span></h3>
{%- endfor %}
