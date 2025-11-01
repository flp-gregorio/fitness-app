<script setup lang="ts">
import { useDark, useToggle } from '@vueuse/core'

const isDark = useDark({
  selector: 'html',
  attribute: 'class',
  valueDark: 'dark',
  valueLight: 'light',
})

const toggleDark = useToggle(isDark)
</script>

<template>
  <header>
    <h1 class="text-gradient">SWOLIFY</h1>
    <button @click="toggleDark()" class="button">
      <span v-if="isDark">🌙</span>
      <span v-else>☀️</span>
    </button>
  </header>
  <main>
    <slot />
  </main>
  <footer>
    <small>Create by </small>
    <a href="https://github.com/flp-gregorio" target="_blank">
      <img src="https://avatars.githubusercontent.com/u/113314823?v=4" alt="pfp" />
      <p>Felip Gregorio</p>
      <i class="fa-brands fa-github"></i>
    </a>
  </footer>
</template>

<style scoped>
header,
footer,
main {
  padding: 1rem;
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
}

header{
  display: flex;
  flex-direction: row;
  width: 100vw;
  justify-content: space-between;
}

main {
  flex: 1;
}

footer {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  align-items: center;
  padding: 2rem 0;
  padding-bottom: 4rem;
}
footer a {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.3rem;
  padding-right: 0.5rem;
  background: var(--background-muted);
  border-radius: 4rem;
  border: 1px solid transparent;
  transition-duration: 200ms;
  text-decoration: none;
}

footer a:hover {
  border-color: var(--color-link);
}

footer a img {
  max-width: 30px;
  aspect-ratio: 1 / 1;
  border-radius: 100%;
}
</style>
