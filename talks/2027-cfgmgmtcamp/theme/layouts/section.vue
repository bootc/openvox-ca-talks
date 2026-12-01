<script setup lang="ts">
import { useSlideContext } from '@slidev/client'
import mark from '../assets/openvox-mark-black.svg?url'

const { $page } = useSlideContext()
</script>

<!-- Section divider: solid orange with a large, faint OpenVox mark. -->
<template>
  <div class="slidev-layout section h-full grid items-center relative overflow-hidden">
    <img :src="mark" alt="" aria-hidden="true" class="absolute -right-12 -bottom-12 h-[120%] w-auto opacity-10 pointer-events-none">
    <span class="absolute right-8 bottom-6 text-sm opacity-60">{{ $page }}</span>
    <div class="relative">
      <slot />
    </div>
  </div>
</template>
