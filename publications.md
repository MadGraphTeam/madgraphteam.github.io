---
layout: page
title: Publications
subtitle: Papers by and for the MadGraph collaboration.
---

{% include tool-filter-banner.html %}

<div class="pub-tabs">

  <nav class="pub-tab-nav" role="tablist" aria-label="Publication categories">
    <button class="pub-tab-btn active" role="tab" aria-selected="true"
            aria-controls="tab-main" data-tab="main">MadGraph releases</button>
    <button class="pub-tab-btn" role="tab" aria-selected="false"
            aria-controls="tab-contributing" data-tab="contributing">Contributing papers</button>
    <button class="pub-tab-btn" role="tab" aria-selected="false"
            aria-controls="tab-external" data-tab="external">External tools</button>
  </nav>

  <div class="pub-tab-panel active" id="tab-main" role="tabpanel">
    <div class="publications-list">
      {% for pub in site.data.publications.main %}
      {% include publication.html pub=pub %}
      {% endfor %}
    </div>
  </div>

  <div class="pub-tab-panel" id="tab-contributing" role="tabpanel">
    {% assign sections = site.data.publications.contributing %}
    <nav class="pub-section-nav" aria-label="Topics">
      {% for sec in sections %}{% if sec.papers.size > 0 %}
      <a href="#{{ sec.id }}">{{ sec.section }} <span class="pub-section-count">{{ sec.papers | size }}</span></a>
      {% endif %}{% endfor %}
    </nav>
    {% for sec in sections %}{% if sec.papers.size > 0 %}
    <section class="pub-section" id="{{ sec.id }}">
      <h2 class="pub-section-title">{{ sec.section }}</h2>
      <div class="publications-list">
        {% for pub in sec.papers %}
        {% include publication.html pub=pub %}
        {% endfor %}
      </div>
    </section>
    {% endif %}{% endfor %}
  </div>

  <div class="pub-tab-panel" id="tab-external" role="tabpanel">
    <div class="publications-list">
      {% for pub in site.data.publications.external %}
      {% include publication.html pub=pub %}
      {% endfor %}
    </div>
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
    panels.forEach(function(p) { p.classList.remove('active'); });
    var panel = document.getElementById('tab-' + tab);
    if (panel) panel.classList.add('active');
  }

  function highlightPub(id) {
    var el = document.getElementById(id);
    if (!el) return;
    var panel = el.closest('.pub-tab-panel');
    if (panel) activate(panel.id.replace('tab-', ''));
    requestAnimationFrame(function() {
      el.scrollIntoView({ block: 'center' });
      el.classList.add('pub-highlighted');
    });
  }

  function handleHash() {
    var hash = location.hash.replace('#', '');
    if (!hash) return;
    if (hash.startsWith('pub-')) {
      highlightPub(hash);
      return;
    }
    var valid = Array.from(buttons).some(function(b) { return b.dataset.tab === hash; });
    if (valid) { activate(hash); return; }
    var el = document.getElementById(hash);
    var panel = el && el.closest('.pub-tab-panel');
    if (panel) {
      activate(panel.id.replace('tab-', ''));
      requestAnimationFrame(function() { el.scrollIntoView({ block: 'start' }); });
    }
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

{% include tool-filter.html items=".publication-item" what="Publications on" all="Show all publications" %}
<script>
(function() {
  if (!document.documentElement.classList.contains('is-tool-filtered')) return;
  // show every tab that has a match, with its tab label as heading, and hide empty sections
  document.querySelectorAll('.pub-section').forEach(function(sec) {
    sec.hidden = !sec.querySelector('.publication-item:not([hidden])');
  });
  document.querySelectorAll('.pub-tab-panel').forEach(function(panel) {
    var has = !!panel.querySelector('.publication-item:not([hidden])');
    panel.classList.toggle('has-match', has);
    if (has) {
      var btn = document.querySelector('.pub-tab-btn[data-tab="' + panel.id.replace('tab-', '') + '"]');
      var h = document.createElement('h2');
      h.className = 'pub-section-title tool-filter-heading';
      h.textContent = btn ? btn.textContent : '';
      panel.insertBefore(h, panel.firstChild);
    }
  });
})();
</script>

