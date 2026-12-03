<script setup>
/* 推荐歌单卡片墙，点卡片进 playlistDetail */
import { defineOptions, nextTick, onActivated, onMounted, ref } from 'vue'
import { storeToRefs } from 'pinia'
import { onBeforeRouteLeave, useRouter } from 'vue-router'
import { musicStatus } from '@/store'
import { normalBack } from '@/utils/MessageBack'
import { PLAYTYPE, formatCount, toHttps, toThumb } from '@/utils/music'
import { saveScroll, takeScroll, clearScroll } from '@/composables/useScrollMemory'
import ListHeader from './components/listHeader.vue'
import EmptyState from './components/emptyState.vue'
import defaultCover from '@/assets/image/109951173012411790.jpg'

defineOptions({
  name: 'HotPlayList'
})

const router = useRouter()
const store = musicStatus()
const { recommendedPlayLists } = storeToRefs(store)
// 正在拉取歌单歌曲的 id，防止连点
const playingId = ref('')
// 区分还在加载和加载完但没数据，否则接口失败会一直停在骨架屏
const loading = ref(true)

const SCROLL_KEY = 'hotPlayList'
const wrapRef = ref(null)
// 卡片墙自己就是滚动容器（.hot-wrap 设了 overflow-y: auto）
const getScroller = () => wrapRef.value

// 进详情存滚动位置，去别处则清掉
onBeforeRouteLeave(to => {
  if (to.name === 'playlistDetail') saveScroll(SCROLL_KEY, getScroller())
  else clearScroll(SCROLL_KEY)
})

// 卡片封面实际 200px 左右，取 400 的图够 2x 屏用，别拉原图
const coverOf = item => toThumb(toHttps(item?.picUrl) || '', 400) || defaultCover

// 卡片上直接播：只取歌曲，不进详情、不改当前浏览的歌单
const playPlaylist = async (item, event) => {
  event?.stopPropagation()
  if (playingId.value) return
  playingId.value = item.id
  try {
    const songs = await store.fetchPlaylistTracks(item.id, 100)
    if (!songs.length) return normalBack('warning', '这个歌单还没有歌')
    store.playFromList(songs, songs[0], PLAYTYPE.HOT, item.id)
  } catch (error) {
    normalBack('error', '获取歌单歌曲失败，请稍后再试')
  } finally {
    playingId.value = ''
  }
}

const openPlaylist = item => {
  router.push({
    name: 'playlistDetail',
    params: { id: String(item.id) },
    // 名字放 query 让详情页首屏立刻有标题，真正的元信息仍以接口为准
    query: item.name ? { name: item.name } : {}
  })
}

const restoreScroll = async () => {
  const top = takeScroll(SCROLL_KEY)
  if (top <= 0) return
  // 等卡片渲染完、高度稳定后再恢复，否则会被钳到 0
  await nextTick()
  requestAnimationFrame(() => {
    const el = getScroller()
    if (el) el.scrollTop = top
  })
}

onMounted(async () => {
  // 已有数据就不重复请求，返回页面时保留现场
  if (recommendedPlayLists.value.length) {
    loading.value = false
  } else {
    await musicStatus().setRecommendedPlayLists()
    loading.value = false
  }
})

// 页面被 KeepAlive 缓存后 onMounted 不会再跑，从详情页返回靠这个钩子恢复
let activatedOnce = false
onActivated(() => {
  if (!activatedOnce) {
    activatedOnce = true
    return
  }
  restoreScroll()
})
</script>

<template>
  <div ref="wrapRef" class="hot-wrap scroll-visible">
    <ListHeader
      flush
      :show-play="false"
      title="热门歌单"
      :sub="`为你精选 · 共 ${recommendedPlayLists.length} 个歌单`"
    />

    <!-- 加载骨架：避免一进来是空白 -->
    <div v-if="loading" class="hot-grid">
      <div v-for="n in 10" :key="n" class="hot-card is-skeleton">
        <div class="hot-cover skeleton"></div>
        <div class="hot-info">
          <div class="sk-line w-3/4"></div>
          <div class="sk-line w-1/2"></div>
        </div>
      </div>
    </div>

    <!-- 接口失败/无数据：给个明确状态，不要一直卡在骨架屏 -->
    <EmptyState
      v-else-if="!recommendedPlayLists.length"
      title="暂时拿不到推荐歌单"
      tip="稍后再试"
    />

    <div v-else class="hot-grid">
      <article
        v-for="item in recommendedPlayLists"
        :key="item.id"
        class="hot-card"
        @click="openPlaylist(item)"
      >
        <div class="hot-cover">
          <img :src="coverOf(item)" alt="" loading="lazy" referrerpolicy="no-referrer" />
          <!-- 播放量角标 -->
          <span class="hot-count" :title="`${item.playCount} 次播放`">
            <i class="iconfont icon-bofang"></i>
            {{ formatCount(item.playCount) }}
          </span>
          <!-- hover 浮现的播放按钮：直接播整个歌单，不进详情 -->
          <button
            class="hot-play"
            type="button"
            title="播放全部"
            :disabled="playingId === item.id"
            @click.stop="playPlaylist(item, $event)"
          >
            <i class="iconfont icon-bofang"></i>
          </button>
        </div>
        <div class="hot-info">
          <h3 class="hot-name" :title="item.name">{{ item.name }}</h3>
          <p class="hot-desc" :title="item.copywriter">{{ item.copywriter || '推荐歌单' }}</p>
          <p class="hot-meta">{{ item.trackCount }} 首</p>
        </div>
      </article>
    </div>
  </div>
</template>

<style scoped>
.hot-wrap {
  /* 和其他列表页一样绝对定位铺满，切到详情页时才能和新页面重叠做滑动 */
  position: absolute;
  inset: 0;
  overflow-y: auto;
  padding: 0.75rem 0.9rem 1.2rem;
}

/* 响应式卡片墙：窄屏 2 列，逐步加到 5 列 */
.hot-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.9rem 0.75rem;
}

@media (min-width: 640px) {
  .hot-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (min-width: 1024px) {
  .hot-grid {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

@media (min-width: 1280px) {
  .hot-grid {
    grid-template-columns: repeat(5, minmax(0, 1fr));
  }
}

.hot-card {
  min-width: 0;
  cursor: pointer;
}

.hot-cover {
  position: relative;
  aspect-ratio: 1 / 1;
  overflow: hidden;
  border-radius: 0.75rem;
  background: rgba(255, 255, 255, 0.06);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.28);
}

.hot-cover img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.35s ease;
}

.hot-card:hover .hot-cover img {
  transform: scale(1.06);
}

.hot-count {
  position: absolute;
  top: 0.4rem;
  right: 0.45rem;
  display: inline-flex;
  align-items: center;
  gap: 0.15rem;
  padding: 0.1rem 0.38rem;
  border-radius: 9999px;
  /* 用不透明度更高的纯色代替 backdrop-filter：卡片一多，每张都在实时采样背后像素，滚动会明显掉帧 */
  background: rgba(0, 0, 0, 0.62);
  color: #ffffff;
  font-size: 0.62rem;
  font-variant-numeric: tabular-nums;
}

.hot-count .iconfont {
  font-size: 0.62rem;
}

/* hover 才出现的播放按钮，避免静态时太吵 */
.hot-play {
  position: absolute;
  right: 0.5rem;
  bottom: 0.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 1.9rem;
  height: 1.9rem;
  padding: 0;
  border: 0;
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.92);
  color: #1f2937;
  cursor: pointer;
  opacity: 0;
  transform: translateY(4px) scale(0.9);
  transition:
    opacity 0.25s ease,
    transform 0.25s ease;
}

.hot-card:hover .hot-play,
.hot-play:focus-visible {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.hot-play:disabled {
  cursor: wait;
}

/* 触摸设备/窄屏没有 hover，播放按钮一直显示 */
@media (hover: none), (max-width: 767.98px) {
  .hot-play {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.hot-info {
  padding: 0.4rem 0.1rem 0;
}

.hot-name {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-size: 0.82rem;
  font-weight: 600;
  line-height: 1.35;
  color: #ffffff;
}

.hot-desc {
  margin-top: 0.15rem;
  overflow: hidden;
  font-size: 0.68rem;
  color: rgba(255, 255, 255, 0.55);
  white-space: nowrap;
  text-overflow: ellipsis;
}

.hot-meta {
  margin-top: 0.1rem;
  font-size: 0.66rem;
  color: rgba(255, 255, 255, 0.4);
}

/* 骨架屏 */
.hot-card.is-skeleton {
  pointer-events: none;
}

.skeleton,
.sk-line {
  background: rgba(255, 255, 255, 0.09);
  animation: hot-pulse 1.4s ease-in-out infinite;
}

.hot-cover.skeleton {
  animation: hot-pulse 1.4s ease-in-out infinite;
}

.sk-line {
  height: 0.55rem;
  margin-top: 0.45rem;
  border-radius: 9999px;
}

@keyframes hot-pulse {
  0%,
  100% {
    opacity: 0.55;
  }

  50% {
    opacity: 1;
  }
}
</style>
