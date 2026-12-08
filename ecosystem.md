---
layout: page
title: Ecosystem
subtitle: The codes and features of MadGraph7, its plugins and associated tools.
---

{% assign groups = site.data.ecosystem.groups %}
{% assign team = site.data.team.people %}
{% assign pubs = site.data.publications.main | concat: site.data.publications.external %}
{% for s in site.data.publications.contributing %}{% assign pubs = pubs | concat: s.papers %}{% endfor %}

{% for g in groups %}
<section class="eco-group" id="{{ g.id }}">
  <h2 class="pub-section-title">{{ g.group }}</h2>
  <div class="eco-grid">
    {% for it in g.items %}
    {% assign n_people = 0 %}{% for p in team %}{% if p.tools contains it.id %}{% assign n_people = n_people | plus: 1 %}{% endif %}{% endfor %}
    {% assign n_pubs = 0 %}{% for p in pubs %}{% if p.tools contains it.id %}{% assign n_pubs = n_pubs | plus: 1 %}{% endif %}{% endfor %}
    <article class="eco-card" id="{{ it.id }}">
      <div class="eco-head">
        <div class="eco-name">{{ it.name }}</div>
        {% if it.docs or it.code %}<div class="eco-links">{% if it.docs %}<a class="eco-link" href="{{ it.docs }}" target="_blank" rel="noopener noreferrer">Docs</a>{% endif %}{% if it.code %}<a class="eco-link" href="{{ it.code }}" target="_blank" rel="noopener noreferrer">Code</a>{% endif %}</div>{% endif %}
      </div>
      <div class="eco-what">{{ it.what }}</div>
      <div class="eco-buttons">
        {% if n_people > 0 %}<a class="eco-btn" href="{{ '/team/' | relative_url }}?tool={{ it.id }}">Contributors <span>{{ n_people }}</span></a>{% endif %}
        {% if n_pubs > 0 %}<a class="eco-btn" href="{{ '/publications/' | relative_url }}?tool={{ it.id }}">Publications <span>{{ n_pubs }}</span></a>{% endif %}
      </div>
    </article>
    {% endfor %}
  </div>
</section>
{% endfor %}

<script>
(function() {
  function highlight() {
    document.querySelectorAll('.eco-highlighted').forEach(function(x) { x.classList.remove('eco-highlighted'); });
    var el = location.hash && document.getElementById(location.hash.slice(1));
    if (el && el.classList.contains('eco-card')) el.classList.add('eco-highlighted');
  }
  highlight();
  window.addEventListener('hashchange', highlight);
})();
</script>
