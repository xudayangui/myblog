---
title: 分类
description: 按分类浏览全部文章
sidebar: false
aside: false
editLink: false
lastUpdated: false
---

<script setup>
import { computed } from 'vue'
import { data as posts } from './.vitepress/theme/posts.data.js'

// 按领域组织分类，与首页栏目一一对应；未列出的分类归入「工具」
const DOMAINS = [
  { id: '前端', cats: ['JavaScript', 'Vue', 'React', 'CSS'] },
  { id: '后端', cats: ['后端', 'Node.js'] },
  { id: '人工智能', cats: ['人工智能'] },
  { id: '工具', cats: [] }
]

const byCat = computed(() => {
  const map = new Map()
  for (const post of posts) {
    for (const cat of post.categories.length ? post.categories : ['未分类']) {
      if (!map.has(cat)) map.set(cat, [])
      map.get(cat).push(post)
    }
  }
  return map
})

const domains = computed(() => {
  const known = new Set(DOMAINS.flatMap((d) => d.cats))
  return DOMAINS.map((d) => {
    const names = d.cats.length
      ? d.cats
      : [...byCat.value.keys()].filter((c) => !known.has(c))
    const groups = names
      .filter((c) => byCat.value.has(c))
      .map((c) => [c, byCat.value.get(c)])
      .sort((a, b) => b[1].length - a[1].length)
    return { id: d.id, groups, count: groups.reduce((n, [, l]) => n + l.length, 0) }
  }).filter((d) => d.groups.length)
})

// 分类锚点：与领域同名时加前缀，避免 id 重复
const catId = (cat) => (DOMAINS.some((d) => d.id === cat) ? 'cat-' + cat : cat)
</script>

# 分类

<nav class="index-bar" aria-label="分类索引">
  <div v-for="d in domains" :key="d.id" class="index-row">
    <a class="index-domain" :href="'#' + d.id">{{ d.id }} <span>{{ d.count }}</span></a>
    <a v-for="[cat, list] in d.groups" :key="cat" class="post-tag" :href="'#' + catId(cat)">{{ cat }} · {{ list.length }}</a>
  </div>
</nav>

<section v-for="d in domains" :key="d.id" :id="d.id" class="domain-block">
  <div class="domain-title">{{ d.id }} <span class="count">· {{ d.count }} 篇</span></div>
  <div v-for="[cat, list] in d.groups" :key="cat" :id="catId(cat)">
    <div class="archive-year">{{ cat }} <span class="count">· {{ list.length }} 篇</span></div>
    <a v-for="post in list" :key="post.url" :href="post.url" class="post-item">
      <time>{{ post.date }}</time>
      <span class="title">{{ post.title }}</span>
      <span class="arrow" aria-hidden="true">→</span>
    </a>
  </div>
</section>
