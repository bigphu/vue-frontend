<template>
  <div class="auth-layout">
    <div class="auth-card">
      <slot name="header" />
      <slot />
    </div>
  </div>
</template>

<style scoped>
.auth-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  align-items: center;
  justify-content: center;
}

.auth-card {
  display: flex;
  flex-direction: column;
  gap: var(--space-6);
  width: 100%;
  max-width: 420px;
  padding: var(--space-6);
  align-items: center;
}
</style>
