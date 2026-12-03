<script setup>
import { computed, defineOptions, onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { musicStatus } from '@/store'
import { PLAYTYPE } from '@/utils/music'
import { useTableStyle } from '@/composables/useTableStyle'
import { useFavoriteFilter } from '@/composables/useFavoriteFilter'
import ListHeader from './components/listHeader.vue'
import EmptyState from './components/emptyState.vue'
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
    <ListHeader
      title="我喜欢的音乐"
      :sub="subText"
      :can-play="filteredFavorite.length > 0"
      @play-all="playAll"
    />

    <div class="relative flex-1 min-h-0">
      <!-- 空状态区分「本来就没收藏」和「筛选不到」 -->
      <EmptyState
        v-if="!favorite.length"
        icon="icon-aixin"
        title="还没有喜欢的歌曲"
        tip="在歌曲列表或播放控制栏点一下爱心就能收藏"
      />
      <EmptyState
        v-else-if="!filteredFavorite.length"
        icon="icon-sousuo"
        :title="`没有找到「${favoriteKeyword}」相关的歌曲`"
        tip="换个歌名、歌手或专辑试试"
      />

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

<style scoped></style>
