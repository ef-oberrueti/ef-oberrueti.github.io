---
layout: default
title: Projekte
hide_title: true
keywords: Bücher, Spielzeug, Flohmarkt, Eltern, Elternkafi, Kaffee, FerienSpass, Ferienpass, Ferien, Kinder, Schule, Oberrüti, Turnhalle für Alle, Offene Turnhalle, Sport, Spass, Vorträge, Elternvorträge
---
<section class="page-hero">
  <div class="wrap">
    <h1>Projekte</h1>
    <p class="lead">Das organisieren wir für Familien in Oberrüti – für die Kleinsten, für Primarschulkinder und für die ganze Familie.</p>
  </div>
</section>
<div class="page-body">
  <div class="wrap">
    <ul class="card-grid">
      {%- for project in site.events %}{% unless project.hide_from_projects %}
      <li class="card project-card">
        <div class="event-media" style="--img: url('/assets/img/{{ project.flyer }}')">
          <img src="/assets/img/{{ project.flyer }}" alt="" loading="lazy">
        </div>
        <div class="card-body">
          <h2 class="card-title"><a href="{{ project.url }}">{{ project.title }}</a></h2>
          <p class="card-text">{{ project.short }}</p>
          <span class="card-more">Mehr erfahren →</span>
        </div>
      </li>
      {%- endunless %}{% endfor %}
    </ul>
  </div>
</div>
