<script setup lang="ts">
import { useSlideContext } from '@slidev/client'
import mark from '../assets/openvox-mark-black.svg?url'

const { $page } = useSlideContext()
</script>

<!-- Content slide: plain background with a small OpenVox mark in the corner. -->
<template>
  <div class="slidev-layout default">
    <slot />
    <span class="absolute right-20 bottom-7 text-sm" style="color: var(--ov-muted)">{{ $page }}</span>
    <img :src="mark" alt="" aria-hidden="true" class="absolute right-8 bottom-6 h-8 w-auto opacity-80">
  </div>
</template>
