---
layout: default
title: Writing
description: Articles, essays, and research explorations.
permalink: /writing/
---
<section class="page-intro">
  <p class="eyebrow">LONGER FORM</p>
  <h1>Writing<span class="period">.</span></h1>
  <p>Articles, essays, mathematical explanations, and research explorations. Unlike Notes, these are pieces developed at greater length.</p>
</section>

{% assign published_writings = site.writing | where_exp: "item", "item.draft != true" | sort: "date" | reverse %}
{% if published_writings.size > 0 %}
  <section class="note-list full-note-list">
    {% for item in published_writings %}
      <article class="note-row">
        {% if item.date %}<time datetime="{{ item.date | date_to_xmlschema }}">{{ item.date | date: "%d %B %Y" }}</time>{% endif %}
        <div class="note-row-content">
          <h2><a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a></h2>
          {% if item.description %}<p>{{ item.description | escape }}</p>{% endif %}
          {% if item.tags and item.tags.size > 0 %}
            <div class="tag-list">{% for tag in item.tags %}<span>{{ tag }}</span>{% endfor %}</div>
          {% endif %}
        </div>
        <span class="row-arrow">↗</span>
      </article>
    {% endfor %}
  </section>
{% else %}
  <p class="empty-state">No articles published here yet.</p>
{% endif %}
