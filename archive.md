---
layout: collection
title: 时间归档
description: 按年份回溯每一次记录，从最初的环境搭建到最近的问题排查。
permalink: /archive/
---

{% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}

{% for year in posts_by_year %}
<section class="year-section">
  <div class="year-head">
    <h2 class="year-title">{{ year.name }}</h2>
    <span class="year-count">{{ year.items.size }} 篇</span>
  </div>

  <ul class="timeline">
    {% for post in year.items %}
    <li class="timeline-item">
      <span class="timeline-dot" aria-hidden="true"></span>
      <time class="timeline-date" datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%m.%d" }}</time>
      <a class="timeline-title" href="{{ post.url }}">{{ post.title }}</a>
      <span class="post-cat">{{ post.categories | first }}</span>
    </li>
    {% endfor %}
  </ul>
</section>
{% endfor %}
