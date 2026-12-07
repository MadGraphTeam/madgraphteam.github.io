---
layout: page
title: Team
subtitle: An international collaboration of particle physicists advancing Monte Carlo simulation.
---

{% assign people = site.data.team.people %}
<div class="people-grid">
  {% for person in people %}
  {% if person.url %}
  <a href="{{ person.url }}" class="person-card" target="_blank" rel="noopener noreferrer">
  {% else %}
  <div class="person-card">
  {% endif %}
    {% if person.photo %}
    <img class="person-avatar" src="{{ person.photo | relative_url }}" alt="{{ person.name }}" loading="lazy">
    {% else %}
    {% assign name_parts = person.name | split: ' ' %}
    <div class="person-initials" aria-hidden="true">{{ name_parts.first | slice: 0 }}{{ name_parts.last | slice: 0 }}</div>
    {% endif %}
    <div class="person-info">
      <div class="person-name">{{ person.name }}</div>
      <div class="person-role">{{ person.role }}</div>
      <div class="person-affil">{{ person.affiliations | join: ' · ' }}</div>
    </div>
  {% if person.url %}
  </a>
  {% else %}
  </div>
  {% endif %}
  {% endfor %}
</div>
