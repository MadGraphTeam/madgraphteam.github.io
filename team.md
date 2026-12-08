---
layout: page
title: Team
subtitle: An international collaboration of particle physicists advancing Monte Carlo simulation.
---

{% assign people = site.data.team.people %}
{% include tool-filter-banner.html %}

<div class="people-grid">
  {% for person in people %}
  <div class="person-card" id="{{ person.name | slugify: 'latin' }}" data-tools="{{ person.tools | join: ' ' }}">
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
      {% capture inspire_search %}https://inspirehep.net/authors?q={{ person.name | url_encode }}{% endcapture %}
      {% assign inspire_href = person.inspire | default: inspire_search %}
      <div class="person-links">
        {% if person.url %}
        <a class="person-link" href="{{ person.url }}" target="_blank" rel="noopener noreferrer" title="Website" aria-label="{{ person.name }}: website">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V21h14V9.5"/><path d="M10 21v-6h4v6"/></svg>
        </a>
        {% endif %}
        <a class="person-link" href="{{ inspire_href }}" target="_blank" rel="noopener noreferrer" title="INSPIRE" aria-label="{{ person.name }}: INSPIRE profile">
          <!-- INSPIRE icon from Academicons (SIL OFL 1.1) -->
          <svg width="13" height="13" viewBox="0 0 512 512" fill="currentColor" aria-hidden="true"><path fill-rule="evenodd" d="M32 32v448h448V32Zm77.67 79.68a34.08 34.08 0 0 1 34.08 34.07 34.08 34.08 0 0 1-34.08 34.08 34.08 34.08 0 0 1-34.07-34.08 34.08 34.08 0 0 1 34.07-34.07Zm76.17 9.02 64.18.16 116.23 187.26V120.7h59.13v280.62h-61.15L247.98 215.91v185.41h-62.14ZM78.6 203.88h62.14v197.44H78.6Z"/></svg>
        </a>
        {% if person.tools %}
        <button class="person-link person-tools-toggle" type="button" title="Contributed to" aria-label="{{ person.name }}: contributed to" aria-expanded="false">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20.6 13.4 13.4 20.6a2 2 0 0 1-2.8 0L3 13V3h10l7.6 7.6a2 2 0 0 1 0 2.8z"/><circle cx="7.5" cy="7.5" r="1.5"/></svg>
        </button>
        {% endif %}
      </div>
    </div>
    {% if person.tools %}
    <div class="person-tools" role="dialog" aria-label="{{ person.name }} contributed to">
      <div class="person-tools-title">Contributed to</div>
      <div class="person-tools-chips">{% for t in person.tools %}{% for g in site.data.ecosystem.groups %}{% for it in g.items %}{% if it.id == t %}<a class="tool-chip" href="{{ '/ecosystem/' | relative_url }}#{{ t }}">{{ it.name }}</a>{% endif %}{% endfor %}{% endfor %}{% endfor %}</div>
    </div>
    {% endif %}
  </div>
  {% endfor %}
</div>

{% include tool-filter.html items=".person-card" what="Contributors to" all="Show everyone" %}
<script>
(function() {
  function closeAll(except) {
    document.querySelectorAll('.person-card.is-open').forEach(function(c) {
      if (c === except) return;
      c.classList.remove('is-open');
      c.querySelector('.person-tools-toggle').setAttribute('aria-expanded', 'false');
    });
  }
  document.querySelectorAll('.person-card').forEach(function(card) {
    var btn = card.querySelector('.person-tools-toggle');
    if (!btn) return;
    card.classList.add('has-tools');
    card.addEventListener('click', function(e) {
      if (e.target.closest('a')) return;
      var open = !card.classList.contains('is-open');
      closeAll(card);
      card.classList.toggle('is-open', open);
      btn.setAttribute('aria-expanded', String(open));
    });
  });
  document.addEventListener('click', function(e) { if (!e.target.closest('.person-card')) closeAll(); });
  document.addEventListener('keydown', function(e) { if (e.key === 'Escape') closeAll(); });
})();
</script>

