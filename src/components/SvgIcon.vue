<template>
  <component v-if="SvgComponent" :is="SvgComponent" :style="iconStyle" :class="customClass" />
</template>

<script setup lang="ts">
import { defineAsyncComponent, computed } from 'vue'

const props = defineProps<{
  name: string
  size?: number | string // 可选，单位 px 或 em
  color?: string // 可选
  class?: string // 可选自定义类
}>()

const svgModules = import.meta.glob<() => Promise<{ default: import('vue').Component }>>(
  './icons/*.svg',
)

const SvgComponent = computed(() => {
  const loader = svgModules[`./icons/${props.name}.svg`]
  if (!loader) {
    console.error(`Icon ${props.name} not found`)
    return null
  }
  return defineAsyncComponent(loader)
})

const iconStyle = computed(() => ({
  width: props.size ? (typeof props.size === 'number' ? `${props.size}px` : props.size) : '1em',
  height: props.size ? (typeof props.size === 'number' ? `${props.size}px` : props.size) : '1em',
  fill: props.color || 'currentColor', // 依赖 SVG 内部 fill="currentColor"
}))

const customClass = computed(() => props.class || '')
</script>
