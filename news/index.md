---
layout: default
title: News
---

{% assign posts = site.posts | slice: 0, 10 %}

{% for post in posts %}
  <section>
    <h3 style="margin-bottom:0"><a href="{{ post.url }}">{{ post.title }}</a></h3>
    <p class="post-meta" style="margin-top:0">Posted on {{ post.date | date: "%A, %B %Y" }}</p>

    <div class="post-excerpt">{{ post.excerpt }}</div>

    {% if post.excerpt != post.content %}
      <p><a href="{{ post.url }}">Read More &#x21D2;</a></p>
    {% else %}
      <p><a href="{{ post.url }}">Permalink &#x21D2;</a></p>
    {% endif %}
  </section>
{% endfor %}
