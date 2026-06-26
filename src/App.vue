<script setup lang="ts">
import { ref } from 'vue'

const clickCount = ref(0)

function handleClick() {
  clickCount.value += 1
}
</script>

<template>
  <main class="page">
    <section class="panel">
      <h1>Vue 点击按钮示例</h1>
      <p>点击下面的按钮，页面会记录点击次数。</p>

      <button class="action-button" type="button" @click="handleClick">
        点击按钮
      </button>

      <p class="counter">已点击 {{ clickCount }} 次</p>
    </section>
  </main>
</template>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
  font-family:
    Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  color: #1f2937;
  background: #f4f7fb;
}

.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 32px 16px;
}

.panel {
  width: min(100%, 520px);
  padding: 32px;
  border: 1px solid #d8dee9;
  border-radius: 8px;
  background: #ffffff;
  text-align: center;
  box-shadow: 0 16px 48px rgba(15, 23, 42, 0.08);
}

h1 {
  margin: 0 0 12px;
  font-size: 28px;
  line-height: 1.2;
}

p {
  margin: 0;
  color: #526071;
  line-height: 1.6;
}

.action-button {
  margin-top: 24px;
  min-width: 128px;
  min-height: 44px;
  border: 0;
  border-radius: 6px;
  background: #2563eb;
  color: #ffffff;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  transition:
    background 0.2s ease,
    transform 0.2s ease;
}

.action-button:hover {
  background: #1d4ed8;
  transform: translateY(-1px);
}

.action-button:focus-visible {
  outline: 3px solid rgba(37, 99, 235, 0.28);
  outline-offset: 3px;
}

.counter {
  margin-top: 16px;
  font-weight: 700;
  color: #111827;
}

@media (max-width: 480px) {
  .panel {
    padding: 24px;
  }

  h1 {
    font-size: 24px;
  }
}
</style>
