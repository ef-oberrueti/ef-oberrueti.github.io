---
layout: default
title: Projekte
hide_title: true
keywords: Bücher, Spielzeug, Flohmarkt, Eltern, Elternkafi, Kaffee, FerienSpass, Ferienpass, Ferien, Kinder, Schule, Oberrüti, Turnhalle für Alle, Offene Turnhalle, Sport, Spass, Vorträge, Elternvorträge
permalink: /projects
redirect_from:
  - /events/vortrag  # gelöschte Seite (Vortrag 2026 abgesagt)
seo_title: "Projekte für Kinder und Familien · Elternforum Oberrüti"
description: "Alle Angebote des Elternforums Oberrüti für Kleinkinder, Primarschulkinder und die ganze Familie: Turnzwerge, Turnhalle für Alle, FerienSpass, Kinder-Flohmi und mehr."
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
      {%- assign pic = project.cover | default: project.flyer %}
      <li class="card project-card">
        <div class="event-media{% if project.cover %} is-photo{% endif %}" style="--img: url('/assets/img/{{ pic }}')">
          <img src="/assets/img/{{ pic }}" alt="" loading="lazy">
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
