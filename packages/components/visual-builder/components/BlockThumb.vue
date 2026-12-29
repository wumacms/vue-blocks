<script setup>
import { computed } from 'vue'

const props = defineProps({
  name: {
    type: String,
    required: true
  },
  thumbnail: {
    type: String,
    default: ''
  }
})

const LAYOUT_MAP = {
  NavbarBlock: 'navbar',
  HeroBlock: 'hero',
  PartnersBlock: 'partners',
  FooterBlock: 'footer',
  FeaturesBlock: 'features',
  TopTextBottomImageBlock: 'top-image',
  StatsBlock: 'stats',
  LeftImageRightTextBlock: 'split-image-left',
  RightImageLeftTextBlock: 'split-image-right',
  IconWallBlock: 'icon-wall',
  PricingBlock: 'pricing',
  ComparisonTableBlock: 'table',
  CtaBlock: 'cta',
  TestimonialsBlock: 'testimonials',
  FaqBlock: 'faq',
  ContactFormBlock: 'form',
  ServiceListBlock: 'service-list',
  ProductListBlock: 'product-list',
  CourseListBlock: 'course-list',
  TeamBlock: 'team',
  NewsListBlock: 'news-list',
  NewsDetailBlock: 'news-detail'
}

const layout = computed(() => LAYOUT_MAP[props.name] || 'generic')
</script>

<template>
  <div class="w-full h-full">
    <img
      v-if="thumbnail"
      :src="thumbnail"
      alt=""
      loading="lazy"
      class="w-full h-full object-cover"
    />

    <div v-else class="w-full h-full p-3 overflow-hidden">
      <!-- 顶部导航栏 -->
      <div v-if="layout === 'navbar'" class="h-full flex items-center">
        <div class="w-full h-9 rounded-lg bg-white dark:bg-zinc-800 border border-zinc-200 dark:border-zinc-700 shadow-xs flex items-center gap-2 px-2.5">
          <span class="w-4 h-4 rounded-md bg-indigo-500 shrink-0"></span>
          <span class="w-9 h-1 rounded-full bg-zinc-300 dark:bg-zinc-600 shrink-0"></span>
          <span class="flex-1"></span>
          <span class="w-5 h-1 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="w-5 h-1 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="w-5 h-1 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="w-9 h-4 rounded-full bg-indigo-500 shrink-0"></span>
        </div>
      </div>

      <!-- 主视觉首屏 -->
      <div v-else-if="layout === 'hero'" class="h-full grid grid-cols-2 gap-3 items-center">
        <div class="space-y-1.5">
          <span class="block h-2 w-4/5 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
          <span class="block h-2 w-3/5 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
          <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="block h-1 w-4/5 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <div class="flex gap-1.5 pt-1.5">
            <span class="h-4 w-11 rounded-full bg-indigo-500"></span>
            <span class="h-4 w-11 rounded-full border border-zinc-300 dark:border-zinc-600 bg-white dark:bg-zinc-800"></span>
          </div>
        </div>
        <div class="h-20 rounded-lg bg-gradient-to-br from-indigo-500/25 to-indigo-500/5 border border-indigo-500/20 flex items-center justify-center">
          <svg class="w-6 h-6 text-indigo-500/60" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
            <rect x="3" y="3" width="18" height="18" rx="3" />
            <circle cx="8.5" cy="8.5" r="1.5" />
            <path d="M21 15l-5-5L5 21" />
          </svg>
        </div>
      </div>

      <!-- 合作伙伴 Logo 墙 -->
      <div v-else-if="layout === 'partners'" class="h-full flex flex-col items-center justify-center gap-3">
        <span class="h-1.5 w-16 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
        <div class="grid grid-cols-4 gap-1.5 w-full">
          <span v-for="i in 8" :key="i" class="h-5 rounded-md bg-zinc-200/80 dark:bg-zinc-700/70 border border-zinc-200 dark:border-zinc-700/60"></span>
        </div>
      </div>

      <!-- 全局页脚 -->
      <div v-else-if="layout === 'footer'" class="h-full flex flex-col justify-between py-0.5">
        <div class="grid grid-cols-4 gap-2">
          <div v-for="c in 4" :key="c" class="space-y-1">
            <span class="block h-1.5 w-3/5 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
            <span class="block h-1 w-4/5 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
            <span class="block h-1 w-3/5 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          </div>
        </div>
        <div>
          <div class="h-px bg-zinc-200 dark:bg-zinc-700 mb-2"></div>
          <div class="flex items-center justify-between">
            <span class="h-1 w-16 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <div class="flex gap-1">
              <span v-for="i in 3" :key="i" class="w-2.5 h-2.5 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
            </div>
          </div>
        </div>
      </div>

      <!-- 核心特性卡片 -->
      <div v-else-if="layout === 'features'" class="h-full flex flex-col gap-2">
        <div class="flex flex-col items-center gap-1">
          <span class="h-1.5 w-16 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
          <span class="h-1 w-24 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
        </div>
        <div class="grid grid-cols-3 gap-1.5 flex-1">
          <div v-for="i in 3" :key="i" class="rounded-lg border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/80 p-1.5 space-y-1">
            <span class="block w-3.5 h-3.5 rounded-md bg-indigo-500/80"></span>
            <span class="block h-1 w-3/4 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          </div>
        </div>
      </div>

      <!-- 上文下图 -->
      <div v-else-if="layout === 'top-image'" class="h-full flex flex-col items-center gap-1.5">
        <span class="h-1.5 w-20 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
        <span class="h-1 w-28 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
        <div class="flex-1 w-full rounded-lg bg-gradient-to-br from-zinc-200 to-zinc-100 dark:from-zinc-700 dark:to-zinc-800 border border-zinc-200 dark:border-zinc-700 flex items-center justify-center">
          <svg class="w-6 h-6 text-zinc-400 dark:text-zinc-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
            <rect x="3" y="3" width="18" height="18" rx="3" />
            <circle cx="8.5" cy="8.5" r="1.5" />
            <path d="M21 15l-5-5L5 21" />
          </svg>
        </div>
      </div>

      <!-- 关键数据统计 -->
      <div v-else-if="layout === 'stats'" class="h-full grid grid-cols-4 gap-1.5 items-center">
        <div v-for="i in 4" :key="i" class="flex flex-col items-center gap-1.5 py-3 rounded-lg bg-white dark:bg-zinc-800/70 border border-zinc-200 dark:border-zinc-700">
          <span class="h-2.5 w-8 rounded bg-indigo-500/80"></span>
          <span class="h-1 w-10 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
        </div>
      </div>

      <!-- 左右图文排版 -->
      <div v-else-if="layout === 'split-image-left' || layout === 'split-image-right'" class="h-full grid grid-cols-2 gap-3 items-center">
        <div
          class="h-20 rounded-lg bg-gradient-to-br from-zinc-200 to-zinc-100 dark:from-zinc-700 dark:to-zinc-800 border border-zinc-200 dark:border-zinc-700 flex items-center justify-center"
          :class="layout === 'split-image-right' ? 'order-2' : 'order-1'"
        >
          <svg class="w-6 h-6 text-zinc-400 dark:text-zinc-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
            <rect x="3" y="3" width="18" height="18" rx="3" />
            <circle cx="8.5" cy="8.5" r="1.5" />
            <path d="M21 15l-5-5L5 21" />
          </svg>
        </div>
        <div class="space-y-1.5" :class="layout === 'split-image-right' ? 'order-1' : 'order-2'">
          <span class="block h-1.5 w-4/5 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
          <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="block h-1 w-11/12 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <div class="space-y-1 pt-1">
            <div class="flex items-center gap-1.5">
              <span class="w-1.5 h-1.5 rounded-full bg-indigo-500/80"></span>
              <span class="h-1 flex-1 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-1.5 h-1.5 rounded-full bg-indigo-500/80"></span>
              <span class="h-1 flex-1 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-1.5 h-1.5 rounded-full bg-indigo-500/80"></span>
              <span class="h-1 flex-1 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
            </div>
          </div>
        </div>
      </div>

      <!-- 生产力图标墙 -->
      <div v-else-if="layout === 'icon-wall'" class="h-full grid grid-cols-4 grid-rows-2 gap-1.5 py-1">
        <div v-for="i in 8" :key="i" class="rounded-md border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/70 flex items-center justify-center">
          <span class="w-3 h-3 rounded" :class="i % 3 === 0 ? 'bg-indigo-500/70' : 'bg-zinc-300 dark:bg-zinc-600'"></span>
        </div>
      </div>

      <!-- 价格方案对比 -->
      <div v-else-if="layout === 'pricing'" class="h-full grid grid-cols-3 gap-1.5 items-stretch py-1">
        <div
          v-for="i in 3"
          :key="i"
          class="rounded-lg border p-1.5 flex flex-col gap-1"
          :class="i === 2 ? 'border-indigo-500/60 bg-indigo-50/80 dark:bg-indigo-950/40' : 'border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/70'"
        >
          <span class="h-1 w-8 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
          <span class="h-2 w-10 rounded" :class="i === 2 ? 'bg-indigo-500/80' : 'bg-zinc-300 dark:bg-zinc-600'"></span>
          <span class="h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="h-1 w-4/5 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="mt-auto h-3.5 rounded-md" :class="i === 2 ? 'bg-indigo-500' : 'bg-zinc-200 dark:bg-zinc-700'"></span>
        </div>
      </div>

      <!-- 产品能力对比表 -->
      <div v-else-if="layout === 'table'" class="h-full flex flex-col gap-1 py-1">
        <div class="grid grid-cols-4 gap-1.5 items-center pb-1.5 border-b border-zinc-200 dark:border-zinc-700">
          <span class="h-1.5 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
          <span v-for="i in 3" :key="i" class="h-1.5 rounded-full bg-indigo-500/60"></span>
        </div>
        <div v-for="r in 4" :key="r" class="grid grid-cols-4 gap-1.5 items-center flex-1">
          <span class="h-1 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
          <span v-for="c in 3" :key="c" class="h-1 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
        </div>
      </div>

      <!-- 行动号召横幅 -->
      <div v-else-if="layout === 'cta'" class="h-full flex items-center">
        <div class="w-full rounded-xl bg-indigo-500/10 border border-indigo-500/25 px-3 py-3 flex items-center gap-3">
          <div class="flex-1 space-y-1.5">
            <span class="block h-1.5 w-3/4 rounded-full bg-indigo-500/70"></span>
            <span class="block h-1 w-full rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <span class="block h-1 w-2/3 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          </div>
          <span class="h-5 w-12 rounded-full bg-indigo-500 shrink-0"></span>
        </div>
      </div>

      <!-- 用户与客户评价 -->
      <div v-else-if="layout === 'testimonials'" class="h-full grid grid-cols-3 gap-1.5 py-1">
        <div v-for="i in 3" :key="i" class="rounded-lg border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/70 p-1.5 flex flex-col gap-1">
          <div class="flex items-center gap-1.5">
            <span class="w-3 h-3 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <span class="h-1 w-8 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
          </div>
          <span class="h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="h-1 w-5/6 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="h-1 w-2/3 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="mt-auto h-1 w-8 rounded-full bg-indigo-500/60"></span>
        </div>
      </div>

      <!-- 常见问题手风琴 -->
      <div v-else-if="layout === 'faq'" class="h-full flex flex-col justify-center gap-1.5">
        <div v-for="i in 4" :key="i" class="flex items-center justify-between rounded-md border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/60 px-2 py-1.5">
          <span class="h-1 rounded-full bg-zinc-300 dark:bg-zinc-600" :class="i === 1 ? 'w-1/2' : 'w-2/3'"></span>
          <svg class="w-2.5 h-2.5 text-zinc-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="6 9 12 15 18 9" />
          </svg>
        </div>
      </div>

      <!-- 咨询与联系表单 -->
      <div v-else-if="layout === 'form'" class="h-full grid grid-cols-2 gap-3 items-center">
        <div class="space-y-1.5">
          <span class="block h-1.5 w-3/4 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
          <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="block h-1 w-4/5 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
        </div>
        <div class="rounded-lg border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/70 p-2 space-y-1.5">
          <span class="block h-3 rounded-md bg-zinc-100 dark:bg-zinc-700/60 border border-zinc-200 dark:border-zinc-700"></span>
          <span class="block h-3 rounded-md bg-zinc-100 dark:bg-zinc-700/60 border border-zinc-200 dark:border-zinc-700"></span>
          <span class="block h-5 rounded-md bg-zinc-100 dark:bg-zinc-700/60 border border-zinc-200 dark:border-zinc-700"></span>
          <span class="block h-3.5 w-1/2 rounded-md bg-indigo-500"></span>
        </div>
      </div>

      <!-- 服务项目列表 -->
      <div v-else-if="layout === 'service-list'" class="h-full flex flex-col gap-1.5 py-1">
        <div v-for="i in 3" :key="i" class="flex-1 flex items-center gap-2 rounded-lg border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/60 px-2">
          <span class="w-5 h-5 rounded-md bg-indigo-500/20 border border-indigo-500/30 flex items-center justify-center shrink-0">
            <span class="w-2 h-2 rounded bg-indigo-500/70"></span>
          </span>
          <div class="flex-1 space-y-1">
            <span class="block h-1 w-1/2 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <span class="block h-1 w-3/4 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          </div>
          <span class="w-4 h-4 rounded-full border border-zinc-300 dark:border-zinc-600 shrink-0"></span>
        </div>
      </div>

      <!-- 产品展示列表 -->
      <div v-else-if="layout === 'product-list'" class="h-full grid grid-cols-3 gap-1.5 py-1">
        <div v-for="i in 3" :key="i" class="rounded-lg overflow-hidden border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/70 flex flex-col">
          <div class="flex-1 min-h-0 bg-gradient-to-br from-zinc-200 to-zinc-100 dark:from-zinc-700 dark:to-zinc-800"></div>
          <div class="p-1.5 space-y-1">
            <span class="block h-1 w-3/4 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <span class="block h-1 w-1/2 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          </div>
        </div>
      </div>

      <!-- 课程与培训列表 -->
      <div v-else-if="layout === 'course-list'" class="h-full flex flex-col gap-1.5 py-1">
        <div v-for="i in 3" :key="i" class="flex-1 flex gap-2 rounded-lg border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/60 p-1.5">
          <span class="w-12 rounded-md bg-gradient-to-br from-zinc-200 to-zinc-100 dark:from-zinc-700 dark:to-zinc-800 shrink-0"></span>
          <div class="flex-1 space-y-1 py-0.5">
            <span class="block h-1 w-2/3 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
            <span class="block h-1 w-1/3 rounded-full bg-indigo-500/60"></span>
          </div>
        </div>
      </div>

      <!-- 核心团队成员 -->
      <div v-else-if="layout === 'team'" class="h-full grid grid-cols-4 gap-1.5 items-center py-2">
        <div v-for="i in 4" :key="i" class="flex flex-col items-center gap-1">
          <span class="w-7 h-7 rounded-full bg-zinc-200 dark:bg-zinc-700 border-2 border-white dark:border-zinc-800 shadow-xs"></span>
          <span class="h-1 w-8 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
          <span class="h-1 w-6 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
        </div>
      </div>

      <!-- 资讯新闻列表 -->
      <div v-else-if="layout === 'news-list'" class="h-full grid grid-cols-3 gap-1.5 py-1">
        <div v-for="i in 3" :key="i" class="rounded-lg overflow-hidden border border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-800/70 flex flex-col">
          <div class="h-9 bg-gradient-to-br from-zinc-200 to-zinc-100 dark:from-zinc-700 dark:to-zinc-800"></div>
          <div class="p-1.5 space-y-1">
            <span class="block h-1 w-2/3 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
            <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
            <span class="block h-1 w-1/2 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          </div>
        </div>
      </div>

      <!-- 资讯正文排版 -->
      <div v-else-if="layout === 'news-detail'" class="h-full flex flex-col gap-1.5 py-1 px-1">
        <span class="h-2 w-2/3 rounded-full bg-zinc-400 dark:bg-zinc-500"></span>
        <div class="flex items-center gap-1.5">
          <span class="w-2.5 h-2.5 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
          <span class="h-1 w-14 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
        </div>
        <div class="h-10 rounded-lg bg-gradient-to-br from-zinc-200 to-zinc-100 dark:from-zinc-700 dark:to-zinc-800 border border-zinc-200 dark:border-zinc-700"></div>
        <div class="space-y-1">
          <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="block h-1 w-full rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
          <span class="block h-1 w-2/3 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
        </div>
      </div>

      <!-- 通用兜底布局 -->
      <div v-else class="h-full flex flex-col items-center justify-center gap-2">
        <span class="w-8 h-8 rounded-lg border border-dashed border-zinc-300 dark:border-zinc-600 bg-zinc-100 dark:bg-zinc-800"></span>
        <span class="h-1.5 w-16 rounded-full bg-zinc-300 dark:bg-zinc-600"></span>
        <span class="h-1 w-24 rounded-full bg-zinc-200 dark:bg-zinc-700"></span>
      </div>
    </div>
  </div>
</template>
