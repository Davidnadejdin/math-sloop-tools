<template>
  <main class="home-shell">
    <NuxtLink class="tool-card" to="/base-matrix-transformations">
      <h1>Преобразования матриц</h1>
      <i aria-hidden="true">→</i>
    </NuxtLink>
  </main>
</template>

<style scoped>
:global(:root) {
  color-scheme: dark;
}

:global(body) {
  margin: 0;
  min-height: 100vh;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background:
    radial-gradient(circle at 8% 8%, rgba(124, 140, 255, .2), transparent 28rem),
    radial-gradient(circle at 88% 18%, rgba(77, 212, 172, .12), transparent 25rem),
    linear-gradient(145deg, #080b14 0%, #0a1020 55%, #080b14 100%);
  color: #f4f7ff;
}

.home-shell {
  display: grid;
  width: min(100% - 32px, 1440px);
  min-height: 100vh;
  place-items: center;
  margin: 0 auto;
  padding: 30px 0 50px;
}

.tool-card {
  position: relative;
  display: block;
  width: min(100%, 360px);
  border: 1px solid rgba(255, 255, 255, .105);
  border-radius: 20px;
  padding: 26px 28px;
  background: rgba(18, 25, 43, .78);
  box-shadow: 0 24px 70px rgba(0, 0, 0, .34);
  color: #f4f7ff;
  text-decoration: none;
  backdrop-filter: blur(18px);
  transition: transform 160ms ease, border-color 160ms ease, background 160ms ease;
}

.tool-card:hover {
  transform: translateY(-2px);
  border-color: rgba(124, 140, 255, .56);
  background: rgba(26, 34, 58, .84);
}

.tool-card:focus-visible {
  outline: 3px solid rgba(124, 140, 255, .35);
  outline-offset: 3px;
}

h1 {
  max-width: 15ch;
  margin: 0 30px 0 0;
  font-size: 1.1rem;
  line-height: 1.3;
}

.tool-card i {
  position: absolute;
  right: 24px;
  bottom: 23px;
  color: #8e9cff;
  font-size: 1.35rem;
  font-style: normal;
}

@media (max-width: 680px) {
  .home-shell {
    width: min(100% - 20px, 1440px);
    padding-top: 18px;
  }
}
</style>
