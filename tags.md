---
title: 标签
description: 按标签浏览全部文章
sidebar: false
aside: false
editLink: false
lastUpdated: false
---

<script setup>
import { computed } from 'vue'
import { data as posts } from './.vitepress/theme/posts.data.js'

const groups = computed(() => {
  const map = new Map()
  for (const post of posts) {
    for (const tag of post.tags) {
      if (!map.has(tag)) map.set(tag, [])
      map.get(tag).push(post)
    }
  }
  return [...map.entries()].sort((a, b) => b[1].length - a[1].length)
})
</script>

# 标签

<nav class="index-bar tag-cloud" aria-label="标签索引">
  <a v-for="[tag, list] in groups" :key="tag" class="post-tag" :href="'#' + encodeURIComponent(tag)">{{ tag }} · {{ list.length }}</a>
</nav>

<div v-for="[tag, list] in groups" :key="tag" :id="tag">
  <div class="archive-year">{{ tag }} <span class="count">· {{ list.length }} 篇</span></div>
  <a v-for="post in list" :key="post.url" :href="post.url" class="post-item">
    <time>{{ post.date }}</time>
    <span class="title">{{ post.title }}</span>
    <span class="arrow" aria-hidden="true">→</span>
  </a>
</div>
