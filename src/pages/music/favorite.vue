<script setup>
import { computed, defineOptions, onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { musicStatus } from '@/store'
import { PLAYTYPE } from '@/utils/music'
import { useTableStyle } from '@/composables/useTableStyle'
import { useFavoriteFilter } from '@/composables/useFavoriteFilter'
import VirtualSongList from './components/virtualSongList.vue'

defineOptions({
  name: 'FavoriteList'
})

const store = musicStatus()
const { favorite, currentMusicInfo } = storeToRefs(store)
const { markFavoriteClick, isJustFavorite } = useTableStyle()
// 表格数据用过滤后的收藏，关键词来自顶部搜索框（和 searchBar 共用同一个 ref）
const { keyword: favoriteKeyword, filteredFavorite } = useFavoriteFilter()

const subText = computed(() => {
  if (!favoriteKeyword.value) return `共 ${favorite.value.length} 首 · 你在任何地方点过爱心的歌`
  return `共 ${favorite.value.length} 首 · 筛出 ${filteredFavorite.value.length} 首`
})

// 双击播放：切到我喜欢作为当前播放列表，上下首就在收藏里轮转
const playChoose = row => {
  // 刚点过收藏就不算选中歌曲
  if (isJustFavorite()) return
  store.playFromList(filteredFavorite.value, row, PLAYTYPE.FAVORITE)
}

// 播放全部按当前可见列表来，筛了就播筛出来的
const playAll = () => {
  if (!filteredFavorite.value.length) return
  store.playFromList(filteredFavorite.value, filteredFavorite.value[0], PLAYTYPE.FAVORITE)
}

// 再点一次爱心即取消收藏，行会从列表里消失
const toggleFavorite = row => {
  markFavoriteClick()
  store.toggleFavorite(row)
}

// 历史收藏来自旧搜索接口，可能没有封面，进页面时批量补一次
onMounted(() => {
  store.ensureFavoriteCovers()
})
</script>

<template>
  <div class="box-border absolute h-full w-full flex flex-col">
    <!-- 头部，和每日推荐一致 -->
    <header class="fav-head">
      <div class="min-w-0">
        <h1 class="fav-title">我喜欢的音乐</h1>
        <p class="fav-sub">{{ subText }}</p>
      </div>
      <button
        class="fav-play"
        type="button"
        :disabled="!filteredFavorite.length"
        title="从第一首开始播放"
        @click="playAll"
      >
        <i class="iconfont icon-bofang"></i>
        <span>播放全部</span>
      </button>
    </header>

    <div class="relative flex-1 min-h-0">
      <!-- 空状态区分「本来就没收藏」和「筛选不到」 -->
      <div v-if="!favorite.length" class="fav-empty">
        <i class="iconfont icon-aixin empty-heart"></i>
        <p class="text-sm">还没有喜欢的歌曲</p>
        <p class="text-xs text-slate-400">在歌曲列表或播放控制栏点一下爱心就能收藏</p>
      </div>
      <div v-else-if="!filteredFavorite.length" class="fav-empty">
        <i class="iconfont icon-sousuo empty-heart"></i>
        <p class="text-sm">没有找到「{{ favoriteKeyword }}」相关的歌曲</p>
        <p class="text-xs text-slate-400">换个歌名、歌手或专辑试试</p>
      </div>

      <VirtualSongList
        v-else
        :songs="filteredFavorite"
        :current-id="currentMusicInfo.id"
        @row-click="playChoose"
        @favorite-toggle="toggleFavorite"
      />
    </div>
  </div>
</template>

<style scoped>
.fav-head {
  flex: 0 0 auto;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 0.8rem;
  padding: 0.75rem 0.9rem 0.65rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
}

.fav-title {
  font-size: 1.35rem;
  font-weight: 700;
  letter-spacing: 0.02em;
  color: #ffffff;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.fav-sub {
  margin-top: 0.15rem;
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.55);
}

.fav-play {
  flex: 0 0 auto;
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.3rem 0.75rem;
  margin-right: 0.2rem;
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

.fav-play:hover {
  background: rgba(255, 255, 255, 0.22);
  border-color: rgba(255, 255, 255, 0.4);
}

.fav-play:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.fav-play .iconfont {
  font-size: 0.85rem;
}

.fav-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  gap: 0.35rem;
  color: #cbd5e1;
}

.empty-heart {
  font-size: 2.2rem;
  color: rgba(255, 255, 255, 0.28);
}
</style>
