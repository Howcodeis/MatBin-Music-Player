<script setup>
/* 歌单详情：头部信息 + 歌曲列表（30 首一页，触底加载） */
import { computed, defineOptions, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { storeToRefs } from 'pinia'
import { musicStatus } from '@/store'
import { PLAYTYPE, formatCount, toHttps } from '@/utils/music'
import { useTableStyle, useLoadMore } from '@/composables/useTableStyle'
import { usePlayListDetailsFilter } from '@/composables/usePlayListDetailsFilter'
import EmptyState from './components/emptyState.vue'
import ListSkeleton from './components/listSkeleton.vue'
import VirtualSongList from './components/virtualSongList.vue'
import defaultCover from '@/assets/image/109951173012411790.jpg'

defineOptions({
  name: 'PlaylistDetail'
})

const route = useRoute()
const router = useRouter()
const store = musicStatus()

const { playlistSongs, playlistInfo, currentMusicInfo } = storeToRefs(store)
const { markFavoriteClick, isJustFavorite } = useTableStyle()
// 关键词由顶部搜索栏写入（searchBar 里已经接好了），这里只消费过滤结果
const { keyword: playlistKeyword, filteredPlayListDetails } = usePlayListDetailsFilter()

const loading = ref(false)

// 歌单滚动位置记忆：key 按歌单 id 隔离，切到别的歌单不会串位置。
// 前缀避免和 charts / hotPlayList 的 key 撞上。
const songList = ref(null)
const scrollKey = computed(() => `playlist-detail:${String(route.params.id || '')}`)

const cover = computed(() => toHttps(playlistInfo.value.cover) || defaultCover)
const title = computed(() => String(route.query.name || playlistInfo.value.name || '歌单'))
const tags = computed(() => (Array.isArray(playlistInfo.value.tags) ? playlistInfo.value.tags : []))
const description = computed(() => playlistInfo.value.description || '')

// 触底加载要在 watch 之前声明：下面的 watch 带 immediate，setup 阶段就会执行
const { isLoadingMore, handleLoadMore, resetLoadMore } = useLoadMore(async () => {
  // 到底与否由 store 按歌单 trackCount 判断，不看本页条数
  if (store.searchSettings.isPlaylistOverCounts) return null
  const before = playlistSongs.value.length
  await store.loadMorePlaylist()
  return {
    added: playlistSongs.value.length - before,
    hasMore: !store.searchSettings.isPlaylistOverCounts
  }
})

// 歌单 id 变化（含首次进入）都重新拉元信息 + 第一页
watch(
  () => route.params.id,
  async id => {
    if (!id) return
    // 换歌单时清掉上一个歌单的关键词，否则新歌单会莫名其妙只剩几条
    playlistKeyword.value = ''
    resetLoadMore()
    loading.value = true
    await store.setPlaylistDetail(id)
    loading.value = false
  },
  { immediate: true }
)

// 播放全部：按当前筛选结果从头播
const playAll = () => {
  if (!filteredPlayListDetails.value.length) return
  musicStatus().playFromList(
    filteredPlayListDetails.value,
    filteredPlayListDetails.value[0],
    PLAYTYPE.HOT,
    playlistInfo.value.id
  )
}

const playChoose = row => {
  // 刚点过收藏就不算选中歌曲
  if (isJustFavorite()) return
  // 点歌这一刻记下滚动距离，下次进同一歌单仍停在这里
  songList.value?.saveCurrentScroll()
  // 传当前列表当播放队列：之后再浏览别的歌单/重新搜索，不会替换正在播放的队列
  musicStatus().playFromList(
    filteredPlayListDetails.value,
    row,
    PLAYTYPE.HOT,
    playlistInfo.value.id
  )
}

const toggleFavorite = row => {
  markFavoriteClick()
  store.toggleFavorite(row)
}

const hasMore = computed(() => !store.searchSettings.isPlaylistOverCounts)

// 按历史返回，榜单/歌单进来各回各家；没有站内历史才兜底回热门歌单
const goBack = () => {
  const back = router.options.history.state.back
  if (typeof back === 'string' && back.startsWith('/')) router.back()
  else router.push({ name: 'hotPlayList' })
}
</script>

<template>
  <div class="box-border absolute h-full w-full flex flex-col">
    <!-- 歌单头部：左封面，右侧一列放「标题/操作」和「简介」 -->
    <div class="pl-head shrink-0">
      <img class="pl-cover" :src="cover" alt="" loading="lazy" referrerpolicy="no-referrer" />
      <div class="pl-title-row">
        <div class="pl-title-text">
          <h1 class="pl-name" :title="title">{{ title }}</h1>
          <div class="pl-sub">
            <span v-if="playlistInfo.creator" class="pl-creator">
              by {{ playlistInfo.creator }}
            </span>
            <span v-if="tags.length" class="pl-tags">
              <span v-for="tag in tags.slice(0, 3)" :key="tag" class="pl-tag">{{ tag }}</span>
            </span>
            <span class="pl-num">{{ playlistInfo.trackCount || playlistSongs.length }} 首</span>
            <span v-if="playlistInfo.playCount" class="pl-num">
              播放 {{ formatCount(playlistInfo.playCount) }}
            </span>
          </div>
        </div>
        <!-- 操作区：返回在左，播放全部在最右 -->
        <div class="pl-actions">
          <button
            class="pl-back"
            type="button"
            title="返回上一页"
            aria-label="返回上一页"
            @click="goBack"
          >
            <i class="iconfont icon-xiangzuo"></i>
          </button>
          <button
            class="pl-play"
            type="button"
            :disabled="!filteredPlayListDetails.length"
            title="从第一首开始播放"
            @click="playAll"
          >
            <i class="iconfont icon-bofang"></i>
            <span>播放全部</span>
          </button>
        </div>
      </div>

      <!-- 窄屏才显示：统计挪到简介上方 -->
      <p class="pl-stats-mobile">
        {{ playlistInfo.trackCount || playlistSongs.length }} 首
        <span v-if="playlistInfo.playCount">· 播放 {{ formatCount(playlistInfo.playCount) }}</span>
      </p>
      <p v-if="description" class="pl-desc" :title="description">{{ description }}</p>
    </div>

    <!-- 歌曲列表 -->
    <div class="relative flex-1 min-h-0">
      <ListSkeleton v-if="loading" :rows="8" />
      <EmptyState v-else-if="!playlistSongs.length" title="该歌单暂无歌曲" />
      <!-- 搜到了但没匹配：和「歌单本身没歌」区分开 -->
      <EmptyState
        v-else-if="!filteredPlayListDetails.length"
        icon="icon-sousuo"
        :title="`没有找到「${playlistKeyword}」相关的歌曲`"
        tip="换个歌名、歌手或专辑试试"
      />

      <VirtualSongList
        v-else
        ref="songList"
        :songs="filteredPlayListDetails"
        :current-id="currentMusicInfo.id"
        :scroll-memory-key="scrollKey"
        :loading="isLoadingMore"
        :has-more="hasMore"
        @row-click="playChoose"
        @favorite-toggle="toggleFavorite"
        @load-more="handleLoadMore"
      />
    </div>
  </div>
</template>

<style scoped>
/* 歌单头部 */
.pl-head {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  column-gap: 0.8rem;
  align-items: start;
  padding: 0.75rem 0.9rem 0.7rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
}

.pl-cover {
  grid-column: 1;
  grid-row: 1 / 3;
  width: 72px;
  height: 72px;
  border-radius: 0.6rem;
  object-fit: cover;
  background: rgba(255, 255, 255, 0.08);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.3);
}

@media (min-width: 640px) {
  .pl-cover {
    width: 92px;
    height: 92px;
  }
}

/* 右侧第一行：标题/副标题 + 操作按钮 */
.pl-title-row {
  grid-column: 2;
  grid-row: 1;
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
}

.pl-title-text {
  flex: 1;
  min-width: 0;
}

.pl-name {
  overflow: hidden;
  font-size: clamp(1.05rem, 2.1vw, 1.35rem);
  font-weight: 700;
  line-height: 1.3;
  color: #ffffff;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.pl-sub {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.35rem;
  margin-top: 0.25rem;
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.55);
}

.pl-creator {
  color: #99ccff;
}

.pl-tags {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 0.25rem;
}

.pl-tag {
  padding: 0 0.35rem;
  white-space: nowrap;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 9999px;
  font-size: 0.62rem;
  line-height: 1.35;
  color: rgba(255, 255, 255, 0.75);
}

.pl-num {
  font-variant-numeric: tabular-nums;
}

/* 简介：PC 跟在标题行下面，宽度和标题列一致 */
.pl-desc {
  grid-column: 2;
  grid-row: 2;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  margin-top: 0.35rem;
  font-size: 0.66rem;
  line-height: 1.4;
  color: rgba(255, 255, 255, 0.45);
}

/* 窄屏才显示的统计行 */
.pl-stats-mobile {
  grid-column: 2;
  grid-row: 2;
  display: none;
  margin-top: 0.3rem;
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.45);
  font-variant-numeric: tabular-nums;
}

/* 返回按钮：贴右上角 */
.pl-actions {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.pl-play {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.25rem 0.7rem;
  border: 1px solid rgba(255, 255, 255, 0.24);
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.12);
  color: #ffffff;
  font-size: 0.72rem;
  cursor: pointer;
  transition:
    background 0.2s ease,
    border-color 0.2s ease,
    opacity 0.2s ease;
}

.pl-play:hover {
  background: rgba(255, 255, 255, 0.22);
  border-color: rgba(255, 255, 255, 0.4);
}

.pl-play:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.pl-play .iconfont {
  font-size: 0.8rem;
}

.pl-back {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 1.7rem;
  height: 1.7rem;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.06);
  color: rgba(255, 255, 255, 0.82);
  cursor: pointer;
  transition:
    color 0.2s ease,
    background 0.2s ease,
    transform 0.2s ease;
}

.pl-back:hover {
  color: #ffffff;
  background: rgba(255, 255, 255, 0.18);
  transform: translateX(-2px);
}

.pl-back .iconfont {
  font-size: 0.95rem;
}
/* 窄屏：封面只占第一行，统计和简介横向铺满 */
@media (max-width: 767.98px) {
  .pl-cover {
    grid-row: 1;
  }

  .pl-stats-mobile {
    grid-column: 1 / -1;
    grid-row: 2;
    display: block;
    margin-top: 0.5rem;
  }

  .pl-sub .pl-num {
    display: none;
  }

  .pl-desc {
    grid-column: 1 / -1;
    grid-row: 3;
    margin-top: 0.3rem;
  }
}
</style>
