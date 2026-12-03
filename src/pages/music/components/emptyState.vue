<script setup>
import { defineOptions } from 'vue'

defineOptions({
  name: 'EmptyState'
})

defineProps({
  // iconfont 类名：空列表用 icon-bofang，搜不到用 icon-sousuo，收藏为空用 icon-aixin
  icon: { type: String, default: 'icon-bofang' },
  title: { type: String, default: '' },
  tip: { type: String, default: '' }
})
</script>

<template>
  <div class="empty-state">
    <i class="iconfont empty-state__icon" :class="icon" aria-hidden="true"></i>
    <p class="empty-state__title">{{ title }}</p>
    <p v-if="tip" class="empty-state__tip">{{ tip }}</p>
  </div>
</template>

<style scoped>
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  width: 100%;
  height: 100%;
  /* 父级没有确定高度时（如卡片墙）至少也占一块，不至于贴边 */
  min-height: 12rem;
  padding: 1rem;
  text-align: center;
}

.empty-state__icon {
  font-size: 2.2rem;
  color: rgba(255, 255, 255, 0.28);
}

.empty-state__title {
  font-size: 0.82rem;
  color: rgba(255, 255, 255, 0.62);
}

.empty-state__tip {
  font-size: 0.72rem;
  color: rgba(255, 255, 255, 0.42);
}
</style>
