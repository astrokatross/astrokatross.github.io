---
layout: single
title: "Publications"
permalink: /publications/
author_profile: false
classes: wide
---

<div class="kh-publications-page">

  <div class="kh-publications-intro">

    <p class="kh-kicker">My research</p>

    <h1>Publications 💖</h1>

    <p class="kh-lead">
      A selection of my research exploring the radio Universe,
      from twinkling galaxies to baby black holes,
      alongside my work in science education and advocacy.
    </p>

  </div>

  {% assign sorted_publications = site.publications | sort: "date" | reverse %}

<!-- Publication carousel navigation -->
<div class="kh-carousel-controls">

  <button
    type="button"
    class="kh-carousel-arrow"
    aria-label="Scroll publications left"
    onclick="document.querySelector('.kh-publication-carousel').scrollBy({left:-420,behavior:'smooth'})"
  >
    ←
  </button>

  <button
    type="button"
    class="kh-carousel-arrow"
    aria-label="Scroll publications right"
    onclick="document.querySelector('.kh-publication-carousel').scrollBy({left:420,behavior:'smooth'})"
  >
    →
  </button>

</div>

<!-- Publication carousel -->
<div class="kh-publication-carousel"
     role="region"
     aria-label="Publications carousel"
     tabindex="0">

  {% for publication in sorted_publications %}

  <!-- Your existing publication card HTML goes here -->

  {% endfor %}

</div>

  <div class="kh-publication-carousel"
       role="region"
       aria-label="Publications carousel"
       tabindex="0">

    {% for publication in sorted_publications %}

    <article class="kh-publication-card">

      <div class="kh-publication-image">

        {% if publication.image %}

        <img
          src="{{ publication.image | relative_url }}"
          alt="Figure from {{ publication.title | escape }}"
          loading="lazy"
        >

        {% else %}

        <div class="kh-publication-placeholder">
          <span>✦</span>
          <p>Research figure coming soon</p>
        </div>

        {% endif %}

      </div>

      <div class="kh-publication-content">

        <p class="kh-publication-meta">

          {{ publication.date | date: "%Y" }}

          {% if publication.venue %}
            · {{ publication.venue }}
          {% endif %}

        </p>

        <h2>
          {{ publication.title }}
        </h2>

        <p class="kh-publication-description">
          {{ publication.excerpt | markdownify | strip_html | truncatewords: 45 }}
        </p>

        <div class="kh-publication-actions">

          {% if publication.paperurl %}

          <a
            class="btn btn--primary"
            href="{{ publication.paperurl }}"
            target="_blank"
            rel="noopener noreferrer"
          >
            Read paper ↗
          </a>

          {% endif %}

          <a
            class="kh-publication-details"
            href="{{ publication.url | relative_url }}"
          >
            More details →
          </a>

        </div>

      </div>

    </article>

    {% endfor %}

  </div>

  <p class="kh-carousel-hint">
    ← Scroll to explore more publications →
  </p>

</div>