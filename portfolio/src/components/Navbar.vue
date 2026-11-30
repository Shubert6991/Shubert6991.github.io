<script setup lang="ts">
import ThemeToggleButton from './ThemeToggleButton.vue'
import data from '../data/navbar.json'
</script>

<template>
  <header
    class="font-mono flex flex-row justify-between text-text dark:text-text-dark min-h-[52px] items-center gap-[16px] border-b-1 border-surface-0 dark:boder-surface-0-dark bg-crust dark:bg-crust-dark px-[16px]"
  >
    <!-- buttons -->
    <div aria-hidden="true" class="flex flex-none gap-[8px]">
      <span class="bg-red dark:bg-red-dark w-[12px] h-[12px] rounded-full"></span>
      <span class="bg-peach dark:bg-peach-dark w-[12px] h-[12px] rounded-full"></span>
      <span class="bg-green dark:bg-green-dark w-[12px] h-[12px] rounded-full"></span>
    </div>
    <!-- prompt -->
    <div
      aria-live="polite"
      class="flex flex-1 min-w-0 items-center overflow-hidden text-sm whitespace-nowrap"
    >
      <span class="text-green dark:text-green-dark">{{ data.user }}@{{ data.host }}</span>
      <span>:</span>
      <span class="overflow-hidden text-blue dark:text-blue-dark text-ellipsis">{{
        data.path
      }}</span>
      <span class="text-green dark:text-green-dark">&nbsp;{{ data.symbol }}</span>
    </div>
    <!-- actions -->
    <div class="flex flex-none items-center gap-[8px]">
      <span
        v-if="data.status.visible"
        class="inline-flex items-center gap-[7px] text-xs"
        :class="`text-${data.status.tone} dark:text-${data.status.tone}-dark`"
      >
        <span
          class="w-[6px] h-[6px] rounded-full"
          :class="`bg-${data.status.tone} dark:bg-${data.status.tone}-dark`"
        ></span>
        {{ data.status.label }}
      </span>
      <a
        v-if="data.resume.download"
        :href="data.resume.href"
        class="inline-flex min-h-[30px] items-center justify-center gap-[6px] border border-surface-0 dark:boder-surface-0-dark rounded-md bg-transparent text-subtext dark:text-subtext-dark px-[9px] text-xs transition hover:border-mauve dark:hover:border-mauve-dark hover:bg-surface-0 hover:dark:bg-surface-0-dark hover:text-text hover:dark:text-text-dark"
        >{{ data.resume.label }}</a
      >
      <ThemeToggleButton />
    </div>
  </header>
</template>
