---
layout: collection
title: 文章目录
description: 所有内容按主题归类，从基础设施到数据库适配，逐篇沉淀。
permalink: /categories/
---

{% for category in site.categories %}
<section class="cat-section">
  <div class="cat-head">
    <h2 class="cat-name">{{ category[0] }}</h2>
    <span class="cat-count">{{ category[1].size }} 篇</span>
  </div>

  <ul class="post-list">
    {% for post in category[1] %}
    <li class="post-row">
      <time class="post-date" datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%Y.%m.%d" }}</time>
      <a class="post-title" href="{{ post.url }}">{{ post.title }}</a>
      {% if post.description %}
      <span class="post-desc">{{ post.description }}</span>
      {% endif %}
    </li>
    {% endfor %}
  </ul>
</section>
{% endfor %}
