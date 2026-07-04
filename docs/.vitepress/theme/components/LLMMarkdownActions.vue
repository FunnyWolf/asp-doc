<script setup lang="ts">
import {computed, ref} from 'vue'
import {useRoute} from 'vitepress'

const route = useRoute()
const showActions = computed(() => route.path.startsWith('/asp/') || route.path.startsWith('/zh/asp/'))
const copied = ref(false)
const downloaded = ref(false)

function markdownPageURL(): string {
  const current = new URL(globalThis.location.href)
  const pathname = current.pathname.replace(/\/+$/u, '').replace(/\.html$/u, '')
  return `${current.origin}${pathname || '/index'}.md`
}

async function fetchMarkdown(): Promise<string> {
  const response = await fetch(markdownPageURL())
  return response.text()
}

function resetSoon(state: typeof copied): void {
  window.setTimeout(() => {
    state.value = false
  }, 2000)
}

async function copyAsMarkdown(): Promise<void> {
  try {
    await navigator.clipboard.writeText(await fetchMarkdown())
    copied.value = true
  } finally {
    resetSoon(copied)
  }
}

function viewAsMarkdown(): void {
  window.open(markdownPageURL(), '_blank')
}

async function downloadMarkdown(): Promise<void> {
  try {
    const url = markdownPageURL()
    const text = await fetchMarkdown()
    const blobUrl = URL.createObjectURL(new Blob([text], {type: 'text/markdown'}))
    const link = document.createElement('a')
    link.href = blobUrl
    link.download = url.split('/').pop() || 'page.md'
    link.click()
    URL.revokeObjectURL(blobUrl)
    downloaded.value = true
  } finally {
    resetSoon(downloaded)
  }
}
</script>

<template>
  <div v-if="showActions" class="llm-markdown-actions" aria-label="Markdown actions">
    <button class="llm-markdown-action" type="button" title="Copy page as Markdown" aria-label="Copy page as Markdown" @click="copyAsMarkdown">
      <svg v-if="copied" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M20 6 9 17l-5-5" />
      </svg>
      <svg v-else viewBox="0 0 24 24" aria-hidden="true">
        <rect x="9" y="9" width="13" height="13" rx="2" />
        <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
      </svg>
    </button>

    <button class="llm-markdown-action" type="button" title="View as Markdown" aria-label="View as Markdown" @click="viewAsMarkdown">
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="M4 4h16v16H4z" />
        <path d="M7 16V8l3 4 3-4v8" />
        <path d="M17 8v8" />
        <path d="m15 14 2 2 2-2" />
      </svg>
    </button>

    <button class="llm-markdown-action" type="button" title="Download Markdown" aria-label="Download Markdown" @click="downloadMarkdown">
      <svg v-if="downloaded" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M20 6 9 17l-5-5" />
      </svg>
      <svg v-else viewBox="0 0 24 24" aria-hidden="true">
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
        <path d="M7 10l5 5 5-5" />
        <path d="M12 15V3" />
      </svg>
    </button>
  </div>
</template>

<style scoped>
.llm-markdown-actions {
  display: inline-flex;
  vertical-align: middle;
  gap: 10px;
  margin: 0;
}

.llm-markdown-action {
  display: inline-flex;
  width: 24px;
  height: 24px;
  align-items: center;
  justify-content: center;
  border: 0;
  color: var(--vp-c-text-3);
  background: transparent;
  cursor: pointer;
  padding: 0;
}

.llm-markdown-action:hover {
  color: var(--vp-c-brand-1);
}

.llm-markdown-action svg {
  width: 18px;
  height: 18px;
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
}

@media (max-width: 640px) {
  .llm-markdown-actions {
    display: flex;
    margin: 12px 0 20px;
  }
}
</style>
