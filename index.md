---
layout: default
title: Academic Researcher
description: Single-page academic website template for a personal research profile.
---

{% assign profile = site.data.profile %}

<section class="hero" id="bio">
  <div class="hero-copy">
    <p class="eyebrow">{{ profile.position }}</p>
    <h1>{{ profile.name }}</h1>
    <p class="lead">{{ profile.bio }}</p>
    <div class="contact-list" aria-label="Contact links">
      {% for item in profile.contact %}
      <a href="{{ item.url }}">{{ item.label }}</a>
      {% endfor %}
    </div>
  </div>
  <aside class="cv-panel" aria-label="Profile summary">
    <dl>
      {% for item in profile.highlights %}
      <div>
        <dt>{{ item.label }}</dt>
        <dd>{{ item.value }}</dd>
      </div>
      {% endfor %}
    </dl>
  </aside>
</section>

<section class="section-block" id="interests">
  <div class="section-heading">
    <p class="eyebrow">Research Interests</p>
    <h2>Scientific Focus</h2>
  </div>
  <div class="tag-list">
    {% for interest in profile.research_interests %}
    <span>{{ interest }}</span>
    {% endfor %}
  </div>
</section>

<section class="section-block" id="projects">
  <div class="section-heading">
    <p class="eyebrow">Research Projects</p>
    <h2>Current Work</h2>
  </div>
  <div class="item-grid">
    {% for project in profile.projects %}
    <article class="item-card">
      <h3>{{ project.title }}</h3>
      <p>{{ project.summary }}</p>
    </article>
    {% endfor %}
  </div>
</section>

<section class="section-block" id="publications">
  <div class="section-heading">
    <p class="eyebrow">Publications</p>
    <h2>Selected Papers</h2>
  </div>
  <ol class="citation-list">
    {% for publication in profile.publications %}
    <li>
      <p>{{ publication.citation }}</p>
      {% if publication.url %}<a href="{{ publication.url }}">Link</a>{% endif %}
    </li>
    {% endfor %}
  </ol>
</section>

<section class="section-block" id="abstracts">
  <div class="section-heading">
    <p class="eyebrow">Conference Abstracts</p>
    <h2>Recent Presentations</h2>
  </div>
  <ol class="citation-list">
    {% for abstract in profile.conference_abstracts %}
    <li>
      <p>{{ abstract.citation }}</p>
      {% if abstract.url %}<a href="{{ abstract.url }}">Abstract</a>{% endif %}
    </li>
    {% endfor %}
  </ol>
</section>

<section class="section-block" id="software">
  <div class="section-heading">
    <p class="eyebrow">GitHub Software</p>
    <h2>Research Tools</h2>
  </div>
  <div class="item-grid">
    {% for software in profile.software %}
    <article class="item-card">
      <h3><a href="{{ software.url }}">{{ software.name }}</a></h3>
      <p>{{ software.summary }}</p>
    </article>
    {% endfor %}
  </div>
</section>
