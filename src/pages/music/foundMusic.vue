<script setup>
/* 每日推荐列表，播放类型记 DAILY */
import { computed, defineOptions, onActivated, onMounted, ref } from 'vue'
import { storeToRefs } from 'pinia'
import { musicStatus } from '@/store'
import { PLAYTYPE } from '@/utils/music'
import { useTableStyle } from '@/composables/useTableStyle'
import ListHeader from './components/listHeader.vue'
import EmptyState from './components/emptyState.vue'
import ListSkeleton from './components/listSkeleton.vue'
import VirtualSongList from './components/virtualSongList.vue'

defineOptions({
  name: 'FoundMusic'
})

const store = musicStatus()
const { dailySongs, currentMusicInfo } = storeToRefs(store)
const { markFavoriteClick, isJustFavorite } = useTableStyle()
// 区分还在加载和加载完但没数据，接口失败时不会一直显示加载中
const loading = ref(true)

// 今天的日期，放在标题下面当副标题
const today = computed(() => {
  const d = new Date()
  return `${d.getMonth() + 1} 月 ${d.getDate()} 日`
})

const playChoose = row => {
  // 刚点过收藏就不算选中歌曲
  if (isJustFavorite()) return
  // 传当前列表当播放队列：之后再浏览别的歌单/重新搜索，不会替换正在播放的队列
  musicStatus().playFromList(dailySongs.value, row, PLAYTYPE.DAILY)
}

// 播放全部：从第一首开始，播放列表就是当日推荐
const playAll = () => {
  if (!dailySongs.value.length) return
  musicStatus().playFromList(dailySongs.value, dailySongs.value[0], PLAYTYPE.DAILY)
}

const toggleFavorite = row => {
  markFavoriteClick()
  store.toggleFavorite(row)
}

const refreshDaily = async () => {
  // 今天的已经拉过就直接用，跨天才重新请求
  if (!store.needRefreshDaily()) {
    loading.value = false
    return
  }
  await store.setDailySongs()
  loading.value = false
}

onMounted(refreshDaily)

// 页面被 KeepAlive 缓存后不会重新挂载，跨天再进来要靠 activated 补一次
let activatedOnce = false
onActivated(() => {
  if (!activatedOnce) {
    activatedOnce = true
    return
  }
  refreshDaily()
})
</script>

<template>
  <div class="box-border absolute h-full w-full flex flex-col">
    <!-- 每日推荐头部 -->
    <ListHeader
      title="每日推荐"
      :sub="`${today} · 根据你的口味生成 · ${dailySongs.length} 首`"
      :can-play="dailySongs.length > 0"
      @play-all="playAll"
    />

    <!-- 歌曲列表 -->
    <div class="relative flex-1 min-h-0">
      <ListSkeleton v-if="loading" :rows="9" />
      <EmptyState
        v-else-if="!dailySongs.length"
        title="暂时拿不到每日推荐"
        tip="稍后再试，或切到别的页面再回来"
      />

      <VirtualSongList
        v-else
        :songs="dailySongs"
        :current-id="currentMusicInfo.id"
        @row-click="playChoose"
        @favorite-toggle="toggleFavorite"
      />
    </div>
  </div>
</template>

<style scoped></style>
