---
layout: page
title: Ecosystem
subtitle: The codes and physics features of MadGraph7, its plugins and associated tools, and the people working on them.
---

{% assign groups = site.data.ecosystem.groups %}
{% assign team = site.data.team.people %}
{% assign pubs = site.data.publications.main | concat: site.data.publications.external %}
{% for s in site.data.publications.contributing %}{% assign pubs = pubs | concat: s.papers %}{% endfor %}

<div class="pub-tabs">

  <nav class="pub-tab-nav" role="tablist" aria-label="Views">
    <button class="pub-tab-btn active" role="tab" aria-selected="true"
            aria-controls="tab-components" data-tab="components">By component</button>
    <button class="pub-tab-btn" role="tab" aria-selected="false"
            aria-controls="tab-people" data-tab="people">By person</button>
  </nav>

  <div class="pub-tab-panel active" id="tab-components" role="tabpanel">
    <p class="eco-note">Names are taken from records: the authors of each paper, and the contributors named in the section footnotes of the MadGraph7 paper. Papers are listed newest first.</p>
    {% for g in groups %}
    <section class="eco-group" id="{{ g.id }}">
      <h2 class="pub-section-title">{{ g.group }}</h2>
      <div class="eco-grid">
        {% for it in g.items %}
        <article class="eco-card" id="eco-{{ it.name | slugify: 'latin' }}">
          <div class="eco-head">
            <div class="eco-name">{{ it.name }}</div>
            {% if it.url %}<a class="eco-code" href="{{ it.url }}" target="_blank" rel="noopener noreferrer">Code</a>{% endif %}
          </div>
          <div class="eco-what">{{ it.what }}</div>
          {% if it.contact %}
          <div class="eco-row"><span class="eco-label">Contact</span><span class="eco-names">{% include eco-author.html a=it.contact %}</span></div>
          {% endif %}
          {% if it.mg7 %}
          <div class="eco-row"><span class="eco-label">MadGraph7</span><span class="eco-names">{% for n in it.mg7 %}<a class="eco-author is-member" href="{{ '/team/' | relative_url }}#{{ n | slugify: 'latin' }}">{{ n }}</a>{% unless forloop.last %}, {% endunless %}{% endfor %}</span></div>
          {% endif %}
          {% for r in it.refs %}
          {% assign pub = pubs | where: "arxiv", r | first %}
          <div class="eco-row">
            {% if pub %}
            <a class="eco-label eco-ref" href="{{ '/publications/' | relative_url }}#pub-{{ r | replace: '/', '-' }}" title="{{ pub.title | escape }}">{{ pub.year }}</a>
            <span class="eco-names">{% assign authors = pub.authors | split: ", " %}{% for a in authors %}{% include eco-author.html a=a %}{% unless forloop.last %}, {% endunless %}{% endfor %}</span>
            {% else %}
            <a class="eco-label eco-ref" href="https://arxiv.org/abs/{{ r }}" target="_blank" rel="noopener noreferrer">arXiv</a>
            <span class="eco-names eco-muted">arXiv:{{ r }}</span>
            {% endif %}
          </div>
          {% endfor %}
        </article>
        {% endfor %}
      </div>
    </section>
    {% endfor %}
  </div>

  <div class="pub-tab-panel" id="tab-people" role="tabpanel">
    <h2 class="pub-section-title">Collaboration members</h2>
    <div class="eco-person-list">
      {% for person in team %}
      {% assign p_parts = person.name | split: " " %}
      {% assign p_last = p_parts.last %}
      {% assign p_first = person.name | slice: 0 %}
      {% capture chips %}{% for g in groups %}{% for it in g.items %}{% assign hit = false %}{% if it.mg7 contains person.name or it.contact == person.name %}{% assign hit = true %}{% endif %}{% unless hit %}{% for r in it.refs %}{% assign pub = pubs | where: "arxiv", r | first %}{% if pub %}{% assign authors = pub.authors | split: ", " %}{% for a in authors %}{% assign a_parts = a | split: " " %}{% assign a_first = a | slice: 0 %}{% if a_parts.last == p_last and a_first == p_first %}{% assign hit = true %}{% endif %}{% endfor %}{% endif %}{% endfor %}{% endunless %}{% if hit %}<a class="eco-chip" href="#eco-{{ it.name | slugify: 'latin' }}">{{ it.name }}</a>{% endif %}{% endfor %}{% endfor %}{% endcapture %}
      {% assign chips = chips | strip %}
      {% if chips != "" %}
      <div class="eco-person-row">
        <a class="eco-person-name" href="{{ '/team/' | relative_url }}#{{ person.name | slugify: 'latin' }}">{{ person.name }}</a>
        <div class="eco-chips">{{ chips }}</div>
      </div>
      {% endif %}
      {% endfor %}
    </div>

    {% capture ext_keys %}{% for g in groups %}{% for it in g.items %}{% for r in it.refs %}{% assign pub = pubs | where: "arxiv", r | first %}{% if pub %}{% assign authors = pub.authors | split: ", " %}{% for a in authors %}{% if a != "et al." %}{% assign a_parts = a | split: " " %}{% assign a_first = a | slice: 0 %}{% assign member = false %}{% for t in team %}{% assign t_parts = t.name | split: " " %}{% assign t_first = t.name | slice: 0 %}{% if t_parts.last == a_parts.last and t_first == a_first %}{% assign member = true %}{% endif %}{% endfor %}{% unless member %}{{ a_parts.last }}|{{ a }};;{% endunless %}{% endif %}{% endfor %}{% endif %}{% endfor %}{% endfor %}{% endfor %}{% endcapture %}
    {% assign ext_keys = ext_keys | strip | split: ";;" | uniq | sort_natural %}
    {% if ext_keys.size > 0 %}
    <h2 class="pub-section-title">Other authors</h2>
    <div class="eco-person-list is-compact">
      {% for key in ext_keys %}
      {% assign n = key | split: "|" | last %}
      <div class="eco-person-row">
        <span class="eco-person-name">{{ n }}</span>
        <div class="eco-chips">{% for g in groups %}{% for it in g.items %}{% assign hit = false %}{% for r in it.refs %}{% assign pub = pubs | where: "arxiv", r | first %}{% if pub %}{% assign authors = pub.authors | split: ", " %}{% if authors contains n %}{% assign hit = true %}{% endif %}{% endif %}{% endfor %}{% if hit %}<a class="eco-chip" href="#eco-{{ it.name | slugify: 'latin' }}">{{ it.name }}</a>{% endif %}{% endfor %}{% endfor %}</div>
      </div>
      {% endfor %}
    </div>
    {% endif %}
  </div>

</div>

<script>
(function() {
  var buttons = document.querySelectorAll('.pub-tab-btn');
  var panels  = document.querySelectorAll('.pub-tab-panel');

  function activate(tab) {
    buttons.forEach(function(b) {
      var match = b.dataset.tab === tab;
      b.classList.toggle('active', match);
      b.setAttribute('aria-selected', String(match));
    });
    panels.forEach(function(p) { p.classList.toggle('active', p.id === 'tab-' + tab); });
  }

  function handleHash() {
    var hash = location.hash.replace('#', '');
    if (!hash) return;
    if (Array.from(buttons).some(function(b) { return b.dataset.tab === hash; })) { activate(hash); return; }
    var el = document.getElementById(hash);
    var panel = el && el.closest('.pub-tab-panel');
    if (!panel) return;
    activate(panel.id.replace('tab-', ''));
    requestAnimationFrame(function() {
      el.scrollIntoView({ block: 'center' });
      document.querySelectorAll('.eco-highlighted').forEach(function(x) { x.classList.remove('eco-highlighted'); });
      el.classList.add('eco-highlighted');
    });
  }

  buttons.forEach(function(btn) {
    btn.addEventListener('click', function() {
      history.replaceState(null, '', '#' + btn.dataset.tab);
      activate(btn.dataset.tab);
    });
  });

  handleHash();
  window.addEventListener('hashchange', handleHash);
})();
</script>
