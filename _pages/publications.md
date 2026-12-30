---
layout: archive
title: "Publications"
excerpt: "Publications of Sam Ihlenfeldt (Samuel D. Ihlenfeldt, Ph.D.), psychometrician and educational measurement researcher specializing in fair assessment and score reporting."
permalink: /publications/
author_profile: true
---

{% include base_path %}

<p>You can also find my articles on <a href="{{ site.author.googlescholar }}">my Google Scholar profile</a>.</p>

<div class="pub-grid">
  {% assign sorted_pubs = site.publications | sort: "date" | reverse %}
  {% for post in sorted_pubs %}
    <article class="pub-card">
      {% if post.cover %}
        <a class="pub-card__media" href="{{ base_path }}{{ post.url }}">
          <img src="{{ base_path }}/files/{{ post.cover }}" alt="Cover page of {{ post.title | escape }}">
        </a>
      {% endif %}

      <div class="pub-card__body">
        <div class="pub-card__date">
          {{ post.date | date: "%B %Y" | upcase }}
        </div>

        <h2 class="pub-card__title">
          <a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a>
        </h2>

        {% if post.venue and post.venue != "" %}
          <p class="pub-card__meta">Published in <em>{{ post.venue }}</em></p>
        {% elsif post.publisher and post.publisher != "" %}
          <p class="pub-card__meta">Published by <em>{{ post.publisher }}</em></p>
        {% elsif post.type and post.type != "" %}
          <p class="pub-card__meta">{{ post.type }}</p>
        {% endif %}

        <div class="pub-card__actions">
          <a class="btn btn--primary pub-btn" href="{{ base_path }}{{ post.url }}">Learn More</a>
        </div>
      </div>
    </article>
  {% endfor %}
</div>
