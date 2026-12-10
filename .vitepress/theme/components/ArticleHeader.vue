<script setup lang="ts">
import { computed } from 'vue'
import { useData, withBase } from 'vitepress'

const { frontmatter, page } = useData()

const date = computed(() => {
  const d = frontmatter.value.date
  if (!d) return ''
  if (d instanceof Date) {
    return `${d.getUTCFullYear()}.${String(d.getUTCMonth() + 1).padStart(2, '0')}.${String(d.getUTCDate()).padStart(2, '0')}`
  }
  return String(d).slice(0, 10).replaceAll('-', '.')
})

const categories = computed(() => {
  const c = frontmatter.value.categories
  if (!c) return []
  return Array.isArray(c) ? c : [c]
})

const tags = computed(() => {
  const t = frontmatter.value.tags
  if (!t) return []
  return Array.isArray(t) ? t : [t]
})

// 阅读时长：构建期由 transformPageData 注入 wordCount，中文约 400 字/分钟
const readingTime = computed(() => {
  const words = Number(frontmatter.value.wordCount) || 0
  if (!words) return null
  return Math.max(1, Math.ceil(words / 400))
})

const title = computed(() => frontmatter.value.title || '')

// 只在 docs/ 下的文章详情页渲染，避免污染归档/分类/标签/技术雷达等页面
const isPost = computed(() => String(page.value.relativePath || '').startsWith('docs/'))

const hasMeta = computed(() => isPost.value && (date.value || categories.value.length || tags.value.length || title.value))

function tagUrl(tag: string) {
  return withBase('/tags') + '#' + encodeURIComponent(tag)
}
</script>

<template>
  <div class="article-header" v-if="hasMeta">
    <h1 class="article-title" v-if="title">{{ title }}</h1>
    <div class="article-kicker">
      <span v-if="categories.length" class="article-cat">{{ categories[0] }}</span>
      <span class="article-sep" v-if="categories.length && date">/</span>
      <span v-if="date" class="article-date">{{ date }}</span>
      <template v-if="readingTime">
        <span class="article-sep" v-if="date">/</span>
        <span class="article-read">约 {{ readingTime }} 分钟</span>
      </template>
    </div>
    <div class="article-rule"></div>
    <nav class="article-tags" v-if="tags.length" aria-label="文章标签">
      <a class="article-tag" v-for="tag in tags" :key="tag" :href="tagUrl(tag)"># {{ tag }}</a>
    </nav>
  </div>
</template>

<style scoped>
.article-header { margin: 0 0 var(--yh-s10); }
.article-title {
  font-family: var(--yh-font-serif);
  font-size: 40px;
  font-weight: 400;
  letter-spacing: -0.03em;
  line-height: 1.4;
  color: var(--yh-n6);
  margin: 0 0 var(--yh-s6);
}
.article-kicker {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--yh-s3);
  font-family: var(--yh-font-mono);
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  color: var(--yh-n2);
}
.article-cat { color: var(--yh-accent); }
.article-sep { color: var(--yh-n1); }
.article-date, .article-read { color: var(--yh-n2); }
.article-rule { width: 24px; height: 2px; background: var(--yh-accent); margin: var(--yh-s5) 0; }
.article-tags { display: flex; flex-wrap: wrap; gap: var(--yh-s2); }
.article-tag {
  font-family: var(--yh-font-mono);
  font-size: 0.75rem;
  color: var(--yh-n3);
  padding: 2px 8px;
  border: 1px solid var(--yh-surface-3);
  border-radius: 2px;
  text-decoration: none;
  transition: color 0.2s, border-color 0.2s;
}
.article-tag:hover { color: var(--yh-accent); border-color: var(--yh-accent); }
</style>
