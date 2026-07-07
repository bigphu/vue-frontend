<template>
  <div
    class="input-wrapper"
    :class="{ 'has-icon': $slots.icon, 'is-error': isError, 'is-disabled': disabled }"
  >
    <div class="prefix-icon" v-if="$slots.icon">
      <slot name="icon" />
    </div>

    <div class="field-wrapper">
      <!-- Không bind v-model vì làm thế sẽ skip toàn bộ các modifiers -->
      <!-- placeholder=" " để :placeholder-shown biết input có giá trị hay chưa -->
      <!-- $attrs bind trước để id/type/handlers của mình luôn thắng attrs lạ -->
      <input
        ref="inputRef"
        v-bind="$attrs"
        :id="inputId"
        :type="computedType"
        :disabled="disabled"
        :required="required"
        placeholder=" "
        @input="onInput"
        @change="onChange"
      />

      <label :for="inputId">
        {{ label }}<span v-if="required" class="required-mark" aria-hidden="true">*</span>
      </label>

      <!-- Đơn vị (lbs, kg, s, etc.) -->
      <span class="suffix" v-if="suffix">{{ suffix }}</span>

      <!-- Nút ẩn/hiện, chỉ dành cho loại password -->
      <button
        v-if="type === 'password'"
        type="button"
        :disabled="disabled"
        @click="togglePasswordVisibility"
      >
        <Pepicon :name="showPassword ? 'eye' : 'eye-closed'" type="print" color="var(--text)" />
      </button>
    </div>

    <!-- Helper text; đổi thành error text (role=alert) khi invalid -->
    <p class="input-note" v-if="noteText" :id="noteId" :role="isError ? 'alert' : undefined">
      {{ noteText }}
    </p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, useId, useTemplateRef } from 'vue'
import { Pepicon } from '@pepicons/vue'

// Cho attrs (autocomplete, name, maxlength, inputmode...) rơi vào <input>, không phải root <div>
defineOptions({ inheritAttrs: false })

// Ref đến biến ở component cha; Các modifers trên v-model sẽ được truyền xuống đây
const [model, modifiers] = defineModel<
  string | number | null,
  'lazy' | 'trim' | 'number' | 'capitalize'
>()

interface Props {
  label: string
  type?:
    | 'text'
    | 'password'
    | 'email'
    | 'number'
    | 'tel'
    | 'url'
    | 'search'
    | 'date'
    | 'time'
    | 'datetime-local'
    | 'month'
    | 'week'
  suffix?: string
  note?: string
  disabled?: boolean
  required?: boolean
  error?: boolean
  errorMessage?: string
}

const props = withDefaults(defineProps<Props>(), {
  type: 'text',
  suffix: '',
  note: '',
  disabled: false,
  required: false,
  error: false,
  errorMessage: '',
})

// SSR-safe & không đụng nhau (thay cho Math.random)
const inputId = useId()
const noteId = `${inputId}-note`

const isError = computed(() => props.error || !!props.errorMessage)
// Error message thay chỗ helper text khi invalid (Material behaviour)
const noteText = computed(() =>
  isError.value && props.errorMessage ? props.errorMessage : props.note,
)

// Cho component cha gọi focus() vào thẻ input bên trong
const inputRef = useTemplateRef('inputRef')
defineExpose({
  focus: () => inputRef.value?.focus(),
})

const showPassword = ref(false)
const computedType = computed(() =>
  props.type === 'password' && showPassword.value ? 'text' : props.type,
)
function togglePasswordVisibility() {
  showPassword.value = !showPassword.value
}

function processModifiers(value: string): string | number {
  let processedValue = value

  if (modifiers.trim) {
    processedValue = processedValue.trim()
  }

  // 'this is a string' => 'This Is A String'
  if (modifiers.capitalize) {
    const strTokens = processedValue.split(' ')
    processedValue = strTokens
      .map((token) => token.charAt(0).toUpperCase() + token.slice(1))
      .join(' ')
  }

  if (modifiers.number) {
    const numberValue = Number(processedValue)
    if (!isNaN(numberValue)) {
      return numberValue
    }
  }

  return processedValue
}

function onInput(event: Event) {
  if (modifiers.lazy) {
    return
  }

  const target = event.target as HTMLInputElement
  model.value = processModifiers(target.value)
}

function onChange(event: Event) {
  const target = event.target as HTMLInputElement
  model.value = processModifiers(target.value)
}
</script>

<style scoped>
.input-wrapper {
  display: grid;
  grid-template-columns: 1fr;
  width: 100%;
  row-gap: var(--space-1);
}

.input-wrapper.has-icon {
  grid-template-columns: auto 1fr;
  column-gap: var(--space-3);
}

.prefix-icon {
  grid-column: 1;
  grid-row: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
}

.has-icon .field-wrapper {
  grid-column: 2;
}

.has-icon .input-note {
  grid-column: 2;
}

.field-wrapper {
  position: relative;
}

.field-wrapper:has(span.suffix) {
  display: flex;
  gap: var(--space-3);
  align-items: center;
}

label {
  position: absolute;
  left: 1rem;
  top: 50%;
  transform: translateY(-50%);

  font-family: var(--font-mono);
  font-weight: var(--weight-bold);
  font-size: var(--text-sm);
  color: var(--text);

  background-color: var(--bg);
  padding: 0 0.2rem;

  pointer-events: none;
  transition:
    top var(--transition-base),
    font-size var(--transition-base),
    color var(--transition-base);
}

/* Nhãn bay lên trên khung khi có value hoặc được focus */
.field-wrapper:has(input:not(:placeholder-shown)) label,
.field-wrapper:focus-within label {
  font-size: var(--text-xs);
  color: var(--brand);
  top: 0;
  padding: 0 0.25rem;
}

.required-mark {
  color: var(--danger);
  margin-left: 0.25em;
}

input {
  width: 100%;
  padding: var(--space-3) 1rem;

  font-family: var(--font-mono);
  font-size: var(--text-sm);
  color: var(--text);

  background-color: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: var(--radius-md);

  transition:
    border-color var(--transition-fast),
    box-shadow var(--transition-fast),
    background-color var(--transition-base);

  outline: none;
}

input:hover:not(:focus):not(:disabled) {
  border-color: var(--color-muted);
}

input:focus {
  border-color: var(--color-brand);
  box-shadow: 0 0 0 3px rgb(17 143 91 / 0.12);
}

/* Tăng padding phải khi có nút show mk */
.field-wrapper:has(button) input {
  padding-right: 3.4rem;
}

/* --- Error state --- */
.is-error label,
.is-error .field-wrapper:focus-within label,
.is-error .field-wrapper:has(input:not(:placeholder-shown)) label {
  color: var(--danger);
}

.is-error input {
  border-color: var(--danger);
}

.is-error input:focus {
  border-color: var(--danger);
  box-shadow: 0 0 0 3px rgb(214 69 69 / 0.14);
}

.is-error .input-note {
  color: var(--danger);
}

.is-disabled {
  opacity: 0.55;
}

.is-disabled input,
.is-disabled button {
  cursor: not-allowed;
}

.suffix {
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  color: var(--text-muted);
  letter-spacing: var(--tracking-wide);
  white-space: nowrap;
  flex-shrink: 0;
}

button {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);

  display: flex;
  align-items: center;
  justify-content: center;

  background: none;
  border: none;
  padding: var(--space-1);
  border-radius: var(--radius-sm);
  cursor: pointer;
  color: var(--text-muted);

  transition:
    color var(--transition-fast),
    background-color var(--transition-fast);
}

button:hover:not(:disabled) {
  color: var(--text);
  background-color: var(--bg-card);
}

button:focus-visible {
  outline: 2px solid var(--color-brand);
  outline-offset: 2px;
}

.input-note {
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  color: var(--text-muted);
  padding: 0 var(--space-2);
  line-height: var(--leading-snug);
}
</style>
