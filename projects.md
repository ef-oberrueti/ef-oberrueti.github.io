---
layout: default
title: Projekte
hide_title: true
keywords: Bücher, Spielzeug, Flohmarkt, Eltern, Elternkaffi, Kaffee, FerienSpass, Ferienpass, Ferien, Kinder, Schule, Oberrüti, Turnhalle für alle, Offene Turnhalle, Sport, Spass, Vorträge, Elternvorträge
permalink: /projects
redirect_from:
  - /events/vortrag  # gelöschte Seite (Vortrag 2026 abgesagt)
seo_title: "Projekte für Kinder und Familien · Elternforum Oberrüti"
description: "Alle Angebote des Elternforums Oberrüti für Kleinkinder, Primarschulkinder und die ganze Familie: Turnzwerge, Turnhalle für alle, FerienSpass, Kinderflohmi und mehr."
---
<section class="page-hero">
  <div class="wrap">
    <h1>Projekte</h1>
    <p class="lead">Das organisieren wir für Familien in Oberrüti – für die Kleinsten, für Primarschulkinder und für die ganze Familie.</p>
  </div>
</section>
<div class="page-body">
  <div class="wrap">
    <ul class="card-grid flyer-grid">
      {%- for project in site.events %}{% unless project.hide_from_projects %}
      {%- comment %} Experiment: Mini-Flyer statt Foto; ohne Flyer ein Platzhalter im Flyer-Stil {% endcomment %}
      <li class="card project-card" style="--accent: {{ project.flyer_farbe | default: '#386f62' }}">
        {%- if project.flyer_pdf %}
        <div class="event-media is-flyer">
          <img src="/assets/img/flyer-mini/{{ project.flyer_pdf | replace: '.pdf', '.webp' }}" alt="Flyer {{ project.title | escape }}" width="700" height="990" loading="lazy">
        </div>
        {%- else %}
        <div class="event-media is-flyer flyer-placeholder">
          <div class="fp-inner">
            <span class="fp-year">{{ site.time | date: "%Y" | plus: 1 }}</span>
            <span class="fp-bar"></span>
            <span class="fp-title">{{ project.title }}</span>
            <span class="fp-short">{{ project.short }}</span>
            <span class="fp-note">Flyer folgt</span>
          </div>
        </div>
        {%- endif %}
        <div class="card-body">
          <h2 class="card-title"><a href="{{ project.url }}">{{ project.title }}</a></h2>
          <p class="card-text">{{ project.short }}</p>
        </div>
      </li>
      {%- endunless %}{% endfor %}
    </ul>
  </div>
</div>
