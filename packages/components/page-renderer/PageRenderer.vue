<script setup>
import { computed, watchEffect, onUnmounted, provide } from 'vue'
import { builtInBlocks } from './blockMap'
import { defaultData } from './defaultData'
import { applyTheme, resolveTheme, blockRegistry } from '@vue-blocks/utils'

defineOptions({
  name: 'PageRenderer'
})

const props = defineProps({
  data: {
    type: [Object, Array],
    default: () => defaultData
  },
  variant: {
    type: [String, Number],
    default: undefined
  },
  theme: {
    type: [String, Number],
    default: undefined
  },
  mode: {
    type: String,
    default: undefined
  },
  navbar: {
    type: [Object, String, Function, Boolean],
    default: undefined
  },
  footer: {
    type: [Object, String, Function, Boolean],
    default: undefined
  },
  seo: {
    type: [Object, Boolean],
    default: undefined
  },
  editable: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['submit', 'select', 'block-select'])

// 提供全局编辑模式上下文，供底层子组件和指令感知
provide('WUMA_EDITOR_MODE', computed(() => props.editable))

// 规范化配置数据，安全兼顾 Array 与 Object 结构
const pageConfig = computed(() => {
  const raw = props.data
  if (Array.isArray(raw)) {
    return {
      variant: props.variant,
      theme: props.theme,
      mode: props.mode,
      seo: undefined,
      navbar: undefined,
      containerClass: '',
      mainClass: '',
      blocks: raw,
      footer: undefined
    }
  }
  return {
    variant: props.variant !== undefined ? String(props.variant) : raw?.variant,
    theme: props.theme !== undefined ? props.theme : raw?.theme,
    mode: props.mode !== undefined ? props.mode : raw?.mode,
    seo: raw?.seo,
    title: raw?.title,
    description: raw?.description,
    keywords: raw?.keywords,
    navbar: raw?.navbar,
    containerClass: raw?.containerClass || '',
    mainClass: raw?.mainClass || '',
    blocks: Array.isArray(raw?.blocks) ? raw.blocks : [],
    footer: raw?.footer
  }
})

// 解析区块组件：物料中心优先，其次内置映射，最后交由 Vue 全局解析（支持外部扩展）
function resolveBlock(type) {
  if (!type) return null
  return blockRegistry.getComponent(type) || builtInBlocks[type] || type
}

// 解析区块在编辑器悬停角标中展示的名称
function resolveBlockTitle(type) {
  if (!type) return ''
  const entry = blockRegistry.get(type)
  return entry?.manifest?.title || type
}

// 统一解析导航栏或页脚配置，支持传入组件对象、组件名字符串、配置对象或布尔值
function resolveBlockConfig(input, defaultType) {
  if (input === false || input === null) return null
  if (input === true) {
    const comp = resolveBlock(defaultType)
    return comp ? { component: comp, props: { variant: pageConfig.value.variant }, raw: { type: defaultType } } : null
  }
  if (!input) return null

  // 1. 如果传入的是 Vue 组件（对象或函数，且没有 type / is 字段）
  if (
    typeof input === 'function' ||
    (typeof input === 'object' && !input.type && !input.is && (input.render || input.setup || input.__vccOpts || input.name))
  ) {
    return {
      component: input,
      props: {
        variant: pageConfig.value.variant
      },
      raw: input
    }
  }

  // 2. 如果传入的是字符串，如 "NavbarBlock"
  if (typeof input === 'string') {
    const comp = resolveBlock(input)
    return comp ? { component: comp, props: { variant: pageConfig.value.variant }, raw: { type: input } } : null
  }

  // 3. 如果传入的是区块配置对象，如 { type: 'NavbarBlock', variant: '1', data: { ... }, styles: { ... } }
  if (typeof input === 'object') {
    const compType = input.type || input.is
    const comp = typeof compType === 'string' ? resolveBlock(compType) : compType
    if (!comp) return null
    return {
      component: comp,
      props: {
        id: input.id,
        variant: resolveBlockVariant(input),
        data: input.data,
        styles: input.styles
      },
      raw: input
    }
  }

  return null
}

// 统一解析区块变体：优先支持全局变体渗透，若区块显式标记了 lockVariant 则锁定自身变体
function resolveBlockVariant(block) {
  if (!block) return '1'
  if (block.lockVariant) {
    return String(block.variant || '1')
  }
  return String(pageConfig.value.variant || block.variant || '1')
}

const resolvedNavbar = computed(() => {
  const target = props.navbar !== undefined ? props.navbar : pageConfig.value.navbar
  return resolveBlockConfig(target, 'NavbarBlock')
})

const resolvedFooter = computed(() => {
  const target = props.footer !== undefined ? props.footer : pageConfig.value.footer
  return resolveBlockConfig(target, 'FooterBlock')
})

// 解析页面 SEO 配置信息
const resolvedSeo = computed(() => {
  if (props.seo === false) return null
  if (props.seo && typeof props.seo === 'object') return props.seo

  const raw = pageConfig.value
  if (raw.seo) return raw.seo
  if (raw.title || raw.description || raw.keywords) {
    return {
      title: raw.title,
      description: raw.description,
      keywords: raw.keywords
    }
  }
  return null
})

// 响应式应用页面级 SEO 信息（设置 document.title 和 meta 标签）
watchEffect(() => {
  const seo = resolvedSeo.value
  if (!seo || typeof document === 'undefined') return

  if (seo.title && typeof seo.title === 'string') {
    document.title = seo.title
  }

  const setMetaTag = (attrName, attrValue, content) => {
    if (!content) return
    let el = document.querySelector(`meta[${attrName}="${attrValue}"]`)
    if (!el) {
      el = document.createElement('meta')
      el.setAttribute(attrName, attrValue)
      el.setAttribute('data-v-blocks-seo', 'true')
      document.head.appendChild(el)
    }
    el.setAttribute('content', content)
  }

  if (seo.description) {
    setMetaTag('name', 'description', seo.description)
  }

  if (seo.keywords) {
    const kw = Array.isArray(seo.keywords) ? seo.keywords.join(', ') : seo.keywords
    setMetaTag('name', 'keywords', kw)
  }

  if (Array.isArray(seo.meta)) {
    seo.meta.forEach((item) => {
      if (item && item.content) {
        const key = item.name ? 'name' : item.property ? 'property' : 'name'
        const val = item.name || item.property
        if (val) {
          setMetaTag(key, val, item.content)
        }
      }
    })
  } else if (typeof seo.meta === 'object' && seo.meta !== null) {
    Object.entries(seo.meta).forEach(([key, val]) => {
      if (typeof val === 'string') {
        const attr = key.startsWith('og:') || key.startsWith('twitter:') ? 'property' : 'name'
        setMetaTag(attr, key, val)
      }
    })
  }
})

onUnmounted(() => {
  if (typeof document === 'undefined') return
  document.querySelectorAll('meta[data-v-blocks-seo="true"]').forEach((el) => el.remove())
})

function handleSubmit(payload, block, index) {
  emit('submit', payload, { block, index })
}

// 可视化编辑态：捕获点击事件并向上冒泡元素选择信息
function handleContainerClick(event) {
  if (!props.editable) return

  const target = event.target
  if (!target) return

  // 若点击源自编辑器自身的内部 UI 控件（例如快捷操作条、浮动按钮等），直接放行
  if (target.closest('[data-wuma-editor-ui]')) return

  // 处于编辑模式，全量阻止默认的链接跳转与按钮行为
  event.preventDefault()
  event.stopPropagation()

  const blockEl = target.closest('[data-wuma-block-id]')
  const fieldEl = target.closest('[data-wuma-field], [data-wuma-field-path]')

  if (blockEl) {
    const blockIndexAttr = blockEl.getAttribute('data-wuma-block-index')
    const payload = {
      blockId: blockEl.getAttribute('data-wuma-block-id') || '',
      blockType: blockEl.getAttribute('data-wuma-block-type') || '',
      blockIndex: blockIndexAttr !== null && blockIndexAttr !== '' ? Number(blockIndexAttr) : undefined,
      fieldName: fieldEl?.getAttribute('data-wuma-field') || undefined,
      fieldPath: fieldEl?.getAttribute('data-wuma-field-path') || undefined,
      targetRect: (fieldEl || blockEl).getBoundingClientRect()
    }
    emit('select', payload)
    emit('block-select', payload)
  } else {
    // 点击在页面容器空白区域（非任何区块内部）：抛出取消选中事件
    emit('select', null)
    emit('block-select', null)
  }
}

// 响应式应用动态主题与明暗模式
const resolvedThemeInfo = computed(() => {
  return pageConfig.value.theme !== undefined ? resolveTheme(pageConfig.value.theme) : null
})

watchEffect(() => {
  if (pageConfig.value.theme !== undefined || pageConfig.value.mode !== undefined) {
    applyTheme({
      theme: pageConfig.value.theme,
      mode: pageConfig.value.mode
    })
  }
})
</script>

<template>
  <!-- 页面全局根容器（挂载 containerClass，统一控制整页背景、字体、最小高度等全局样式） -->
  <div
    :class="pageConfig.containerClass"
    :data-theme="resolvedThemeInfo?.key"
    :data-mode="pageConfig.mode"
    :data-wuma-editable="props.editable ? 'true' : undefined"
    :style="resolvedThemeInfo?.isCustom ? { '--hue': String(resolvedThemeInfo.hue) } : undefined"
    @click.capture="handleContainerClick"
  >
    <!-- 1. 可选导航栏组件（独立于 <main> 外部，属于全局视口头部） -->
    <slot name="navbar">
      <component
        :is="resolvedNavbar.component"
        v-if="resolvedNavbar"
        v-bind="resolvedNavbar.props"
        :data-wuma-block-id="props.editable ? 'navbar' : undefined"
        :data-wuma-block-type="props.editable ? (resolvedNavbar.raw?.type || 'NavbarBlock') : undefined"
        :data-wuma-block-title="props.editable ? resolveBlockTitle(resolvedNavbar.raw?.type || 'NavbarBlock') : undefined"
        @submit="(payload) => handleSubmit(payload, resolvedNavbar.raw, 'navbar')"
      />
    </slot>

    <!-- 2. 页面主体内容区（严格使用语义化 <main> 标签包裹核心区块） -->
    <main :class="pageConfig.mainClass">
      <template
        v-for="(block, index) in pageConfig.blocks"
        :key="block?.id || `${block?.type || 'block'}_${index}`"
      >
        <component
          :is="resolveBlock(block?.type)"
          v-if="block?.type"
          :id="block.id"
          :data-wuma-block-id="props.editable ? (block?.id || `${block?.type || 'block'}_${index}`) : undefined"
          :data-wuma-block-type="props.editable ? block?.type : undefined"
          :data-wuma-block-index="props.editable ? index : undefined"
          :data-wuma-block-title="props.editable ? resolveBlockTitle(block?.type) : undefined"
          :variant="resolveBlockVariant(block)"
          :data="block.data"
          :styles="block.styles"
          @submit="(payload) => handleSubmit(payload, block, index)"
        />
      </template>
    </main>

    <!-- 3. 可选页脚组件（独立于 <main> 外部，属于全局视口底部） -->
    <slot name="footer">
      <component
        :is="resolvedFooter.component"
        v-if="resolvedFooter"
        v-bind="resolvedFooter.props"
        :data-wuma-block-id="props.editable ? 'footer' : undefined"
        :data-wuma-block-type="props.editable ? (resolvedFooter.raw?.type || 'FooterBlock') : undefined"
        :data-wuma-block-title="props.editable ? resolveBlockTitle(resolvedFooter.raw?.type || 'FooterBlock') : undefined"
        @submit="(payload) => handleSubmit(payload, resolvedFooter.raw, 'footer')"
      />
    </slot>
  </div>
</template>
