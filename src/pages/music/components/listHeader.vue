<script setup>
import { defineOptions } from 'vue'

defineOptions({
  name: 'ListHeader'
})

defineProps({
  title: { type: String, default: '' },
  sub: { type: String, default: '' },
  // 播放全部按钮是否可用；showPlay 为 false 时不渲染按钮
  canPlay: { type: Boolean, default: true },
  showPlay: { type: Boolean, default: true },
  // 放在已有内边距的滚动容器里时传 true，避免双重内缩
  flush: { type: Boolean, default: false }
})

defineEmits(['play-all'])
</script>

<template>
  <header class="list-head" :class="{ 'is-flush': flush }">
    <div class="list-head__text">
      <h1 class="list-head__title" :title="title">
        <slot name="title">{{ title }}</slot>
      </h1>
      <p class="list-head__sub" :title="sub">
        <slot name="sub">{{ sub }}</slot>
      </p>
    </div>
    <div class="list-head__actions">
      <slot name="actions" />
      <button
        v-if="showPlay"
        class="list-head__play"
        type="button"
        :disabled="!canPlay"
        title="从第一首开始播放"
        @click="$emit('play-all')"
      >
        <i class="iconfont icon-bofang"></i>
        <span>播放全部</span>
      </button>
    </div>
  </header>
</template>

<style scoped>
.list-head {
  flex: 0 0 auto;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 0.8rem;
  padding: 0.75rem 0.9rem 0.65rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
}

.list-head__text {
  min-width: 0;
}

/* 外层已经有 padding 时，头部只留底部间距 */
.list-head.is-flush {
  padding: 0 0 0.65rem;
  margin-bottom: 0.8rem;
}

/* 用 clamp 顶掉各页面自己的小屏字号断点 */
.list-head__title {
  font-size: clamp(1.05rem, 2.1vw, 1.35rem);
  font-weight: 700;
  letter-spacing: 0.02em;
  line-height: 1.3;
  color: #ffffff;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.list-head__sub {
  margin-top: 0.15rem;
  font-size: 0.7rem;
  line-height: 1.4;
  color: rgba(255, 255, 255, 0.55);
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.list-head__actions {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.list-head__play {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.3rem 0.75rem;
  border: 1px solid rgba(255, 255, 255, 0.24);
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.12);
  color: #ffffff;
  font-size: 0.75rem;
  cursor: pointer;
  transition:
    background 0.2s ease,
    border-color 0.2s ease,
    opacity 0.2s ease;
}

.list-head__play:hover {
  background: rgba(255, 255, 255, 0.22);
  border-color: rgba(255, 255, 255, 0.4);
}

.list-head__play:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.list-head__play .iconfont {
  font-size: 0.85rem;
}
</style>
