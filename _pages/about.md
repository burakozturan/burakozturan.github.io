---
permalink: /
title: "Welcome! I'm Burak"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a Knight Postdoctoral Fellow at the University of Pennsylvania, with the Penn Center on Media, Technology, and Democracy and the Wharton School, working with Duncan Watts. I study the structure and dynamics of online information ecosystems and the social impact of AI, including how LLM agents form social networks and what collective behavior emerges from their interactions.

I received my Ph.D. in Network Science from Northeastern University in 2026, advised by David Lazer. I was a research intern with the Computational Social Science team at Microsoft Research NYC in summer 2025, and I hold an M.Sc. in Social and Economic Data Science from the University of Konstanz. Please see my publications and ongoing projects in the tabs above, and feel free to reach out if anything seems of interest.

<div class="selected-work">
  <h2>Selected work</h2>
  <ul>
  {% assign works = site.publications | where_exp: "p", "p.category != 'working'" | sort: "date" | reverse %}
  {% for p in works limit: 3 %}
    <li><span>{{ p.date | date: "%Y" }}</span><div><a href="{{ p.url }}">{{ p.title }}</a><small>{{ p.venue }}</small></div></li>
  {% endfor %}
  </ul>
</div>
