<script setup>
  const toggleTheme = () => {
    document.documentElement.classList.toggle("dark");
  }
</script>

<template>
  <button @click="toggleTheme" class="inline-flex min-h-[30px] items-center justify-center gap-[6px]
    border border-surface-0 dark:boder-surface-0-dark rounded-md bg-transparent text-subtext
    dark:text-subtext-dark px-[9px] text-xs transition hover:border-mauve
    dark:hover:border-mauve-dark hover:bg-surface-0 hover:dark:bg-surface-0-dark hover:text-text
    hover:dark:text-text-dark">
    Switch Theme
  </button>
</template>
