<template>
  <button
    :type="type"
    :disabled="disabled || loading"
    :class="[
      'base-button',
      `variant-${variant}`,
      `size-${size}`,
      `color-${color}`,
      {
        'is-full': fullWidth,
        'is-loading': loading,
        'is-icon-only': iconOnly,
        'has-arrows': showArrows,
      },
    ]"
  >
    <!-- State layer: lớp phủ hover/focus/press (Material) — filled dùng hiệu ứng đảo màu riêng -->
    <span class="state-layer" aria-hidden="true"></span>

    <span v-if="loading" class="spinner"></span>

    <span class="content" :class="{ 'is-hidden': loading }">
      <span v-if="$slots.icon">
        <slot name="icon"></slot>
      </span>

      <span v-if="!iconOnly" class="label">
        <slot />
      </span>

      <!-- icon sau label, như icon muỗi tên sau chữ next -->
      <span v-if="$slots.trailing">
        <slot name="trailing"> </slot>
      </span>
    </span>
  </button>
</template>

<script setup lang="ts">
import { computed, useSlots } from 'vue'

interface Props {
  // Bậc nhấn mạnh giảm dần: filled > outlined > text
  variant?: 'filled' | 'outlined' | 'text'
  size?: 'sm' | 'md' | 'lg'
  color?: 'brand' | 'secondary' | 'danger'
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  loading?: boolean
  fullWidth?: boolean
  iconOnly?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'filled',
  size: 'md',
  color: 'brand',
  type: 'button',
  disabled: false,
  loading: false,
  fullWidth: false,
  iconOnly: false,
})

// Mũi tên chỉ hợp với nút chữ đơn thuần, tắt khi có icon / loading / icon-only
const slots = useSlots()
const showArrows = computed(
  () => !props.loading && !props.iconOnly && !slots.icon && !slots.trailing,
)
</script>

<style scoped>
.base-button {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  overflow: hidden;

  font-family: var(--font-display);
  font-weight: var(--weight-bold);
  text-transform: uppercase;

  border: 1.5px solid transparent;
  border-radius: var(--radius-md);
  cursor: pointer;
  user-select: none;

  transition:
    background-color var(--transition-base),
    color var(--transition-base),
    border-color var(--transition-base),
    box-shadow var(--transition-fast),
    scale var(--transition-base);
}

.base-button.is-full {
  width: 100%;
}

.base-button:active:not(:disabled) {
  scale: 0.96;
}

.base-button:focus-visible {
  outline: none;
  box-shadow: 0 0 0 3px var(--btn-soft);
}

.base-button:disabled {
  cursor: not-allowed;
  opacity: 0.45;
  scale: 1;
  box-shadow: none;
}

/* Tuỳ chọn màu cho nút */

.color-brand {
  --btn-color: var(--brand);
  --btn-on: var(--bg);
  --btn-invert-border: var(--color-brand-text-dk);
  --btn-soft: rgb(17 143 91 / 0.12);
}

.color-secondary {
  --btn-color: var(--secondary);
  --btn-on: var(--bg);
  --btn-invert-border: var(--color-secondary-text-dk);
  --btn-soft: rgb(85 187 197 / 0.14);
}

.color-danger {
  --btn-color: var(--danger);
  --btn-on: var(--bg);
  --btn-invert-border: var(--color-danger-text-dk);
  --btn-soft: rgb(214 69 69 / 0.14);
}

/* Tuỳ chọn biến thể */
/* Filled */
.variant-filled {
  background-color: var(--btn-color);
  color: var(--btn-on);
  border-color: var(--btn-color);
}

.variant-filled:hover:not(:disabled),
.variant-filled:active:not(:disabled) {
  background-color: var(--bg);
  color: var(--btn-color);
  border-color: var(--btn-invert-border);
  box-shadow: 0 0 0 3px var(--btn-soft);
}

/* Các variant mới dùng state-layer nhẹ theo chuẩn Material */
.variant-outlined {
  background-color: transparent;
  color: var(--btn-color);
  border-color: var(--btn-color);
}
.variant-text {
  background-color: transparent;
  color: var(--btn-color);
}

.state-layer {
  position: absolute;
  inset: 0;
  z-index: 0;
  background-color: currentColor;
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--transition-fast);
}
.base-button:hover:not(:disabled) .state-layer {
  opacity: 0.08;
}
.base-button:focus-visible .state-layer {
  opacity: 0.1;
}
.base-button:active:not(:disabled) .state-layer {
  opacity: 0.12;
}

.content {
  position: relative;
  z-index: 1;
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
}
.content.is-hidden {
  opacity: 0;
}
.icon {
  display: inline-flex;
  align-items: center;
}

.size-sm {
  padding: var(--space-2) var(--space-3);
  font-size: var(--text-xs);
}
.size-md {
  padding: var(--space-3) var(--space-4);
  font-size: var(--text-sm);
}
.size-lg {
  padding: var(--space-4) var(--space-6);
  font-size: var(--text-base);
}

.variant-text.size-sm,
.variant-text.size-md,
.variant-text.size-lg {
  padding-left: var(--space-3);
  padding-right: var(--space-3);
}

/* Icon-only → nút vuông cạnh bằng nhau */
.is-icon-only {
  gap: 0;
  aspect-ratio: 1;
}
.is-icon-only.size-sm {
  padding: var(--space-2);
}
.is-icon-only.size-md {
  padding: var(--space-3);
}
.is-icon-only.size-lg {
  padding: var(--space-4);
}

.has-arrows::before,
.has-arrows::after {
  content: '';
  display: inline-block;
  width: auto;
  opacity: 0;

  transition:
    width var(--transition-base),
    margin var(--transition-base),
    opacity var(--transition-base),
    transform var(--transition-base);
}
.has-arrows::before {
  content: '> >';
}
.has-arrows::after {
  content: '< <';
}

@keyframes float-left {
  0%,
  100% {
    transform: translateX(-4rem);
  }
  50% {
    transform: translateX(-4.4rem);
  }
}
@keyframes float-right {
  0%,
  100% {
    transform: translateX(4rem);
  }
  50% {
    transform: translateX(4.4rem);
  }
}

.has-arrows:hover::before,
.has-arrows:active::before {
  width: auto;
  margin-right: 0.5em;
  opacity: 1;
  transform: translateX(-4rem);
  animation: float-left 1.5s ease-in-out 0.4s infinite;
  transition-delay: 0.1s;
}

.has-arrows:hover::after,
.has-arrows:active::after {
  width: auto;
  margin-left: 0.5em;
  opacity: 1;
  transform: translateX(4rem);
  animation: float-right 1.5s ease-in-out 0.4s infinite;
  transition-delay: 0.1s;
}

.spinner {
  position: absolute;
  z-index: 2;
  width: 1.15em;
  height: 1.15em;
  border: 2px solid currentColor;
  border-top-color: transparent;
  border-radius: var(--radius-full);
  animation: spin 0.7s linear infinite;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
