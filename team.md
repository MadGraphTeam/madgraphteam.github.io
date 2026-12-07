---
layout: page
title: Team
subtitle: An international collaboration of particle physicists advancing Monte Carlo simulation.
---

{% assign people = site.data.team.people %}
{% assign link_keys = "url,inspire" | split: "," %}
<div class="people-grid">
  {% for person in people %}
  <div class="person-card">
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
      {% assign has_links = false %}
      {% for key in link_keys %}{% if person[key] %}{% assign has_links = true %}{% endif %}{% endfor %}
      {% if has_links %}
      <div class="person-links">
        {% for key in link_keys %}
        {% assign href = person[key] %}
        {% if href %}
        {% case key %}
          {% when "url" %}{% assign label = "Website" %}
          {% when "inspire" %}{% assign label = "INSPIRE" %}
        {% endcase %}
        <a class="person-link" href="{{ href }}" target="_blank" rel="noopener noreferrer" title="{{ label }}" aria-label="{{ person.name }}: {{ label }}">
          {% case key %}
          {% when "url" %}<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V21h14V9.5"/><path d="M10 21v-6h4v6"/></svg>
          {% when "inspire" %}<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M14 3H6a1 1 0 0 0-1 1v16a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1V8z"/><path d="M14 3v5h5"/><path d="M8 13h8M8 17h6"/></svg>
          {% endcase %}
        </a>
        {% endif %}
        {% endfor %}
      </div>
      {% endif %}
    </div>
  </div>
  {% endfor %}
</div>

<p class="team-edit-note">
  Missing someone, or is your entry out of date?
  Edit <a href="{{ site.site_repo_url }}/edit/main/_data/team.yml" target="_blank" rel="noopener noreferrer"><code>_data/team.yml</code></a>
  and open a pull request on GitHub.
</p>
