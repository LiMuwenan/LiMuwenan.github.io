---
layout: collection
title: 欢迎来到我的知识库
description: 用 Markdown 记录的技术笔记与思考，按主题整理，按时间沉淀。
---

<section class="section">
  <h2 class="section-title">快速导航</h2>

  <a class="index-link" href="{{ '/categories/' | relative_url }}">
    <span class="index-no">01</span>
    <span class="index-body">
      <span class="index-name">文章目录</span>
      <span class="index-meta">按主题浏览 · {{ site.categories.size }} 个分类</span>
    </span>
    <i class="bi bi-arrow-up-right index-arrow" aria-hidden="true"></i>
  </a>

  <a class="index-link" href="{{ '/archive/' | relative_url }}">
    <span class="index-no">02</span>
    <span class="index-body">
      <span class="index-name">时间归档</span>
      <span class="index-meta">按年份回溯 · {{ site.posts.size }} 篇记录</span>
    </span>
    <i class="bi bi-arrow-up-right index-arrow" aria-hidden="true"></i>
  </a>
</section>

<section class="section">
  <h2 class="section-title">最近更新</h2>

  <ul class="post-list">
    {% for post in site.posts limit: 6 %}
    <li class="post-row">
      <time class="post-date" datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%Y.%m.%d" }}</time>
      <a class="post-title" href="{{ post.url }}">{{ post.title }}</a>
      <span class="post-cat">{{ post.categories | first }}</span>
    </li>
    {% endfor %}
  </ul>
</section>
