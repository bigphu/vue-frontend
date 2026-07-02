<template>
  <div class="input-wrapper" :class="{ 'has-icon': $slots.icon }">
    <div class="prefix-icon" v-if="$slots.icon">
      <slot name="icon" />
    </div>

    <div class="field-wrapper">
      <label :for="inputId">{{ props.label }}</label>

      <!-- Không bind v-model vì làm thế sẽ skip toàn bộ các modifiers -->
      <!-- placeholder=" " để :placeholder-shown biết input có giá trị hay chưa -->
      <input
        :id="inputId"
        :type="computedType"
        placeholder=" "
        @input="onInput"
        @change="onChange"
      />

      <!-- Đơn vị (lbs, kg, s, etc.) -->
      <span>{{ props.suffix }}</span>
      <!-- <span>{{ modifiers }}</span> -->

      <!-- Nút ẩn/hiện, chỉ dành cho loại password -->
      <button v-if="props.type === 'password' && model" @click="togglePasswordVisibility">
        <Pepicon :name="showPassword ? 'eye' : 'eye-closed'" type="print" color="#666" />
      </button>
    </div>

    <p class="input-note" v-if="props.note">
      {{ props.note }}
    </p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { Pepicon } from '@pepicons/vue'

// Ref đến biến ở component cha; Các modifers trên v-model sẽ được truyền xuống đây
const [model, modifiers] = defineModel<string | number, 'lazy' | 'trim' | 'number' | 'capitalize'>()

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
}

const props = withDefaults(defineProps<Props>(), {
  type: 'text',
  suffix: '',
  note: '',
})

// Random ID
const inputId = `input-${Math.random().toString(36).substring(2, 9)}`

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
* {
  box-sizing: border-box;
}

/* Layout: [icon] [field], with the note aligned under the field.
   Grid keeps the icon vertically centered on the field row while the
   note sits in the same column as the input. */
.input-wrapper {
  display: grid;
  grid-template-columns: 1fr;
  row-gap: 0.25rem;
}

.input-wrapper.has-icon {
  grid-template-columns: auto 1fr;
  column-gap: 0.8rem;
}

.prefix-icon {
  grid-column: 1;
  grid-row: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.has-icon .field-wrapper {
  grid-column: 2;
}

.has-icon .input-note {
  grid-column: 2;
}

.field-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

label {
  position: absolute;
  left: 1.6rem;
  top: 50%;
  transform: translateY(-50%);
  background-color: #fff;
  transition: all 0.2s ease-in-out;
  color: #000;
}

.field-wrapper:has(input:not(:placeholder-shown)) label,
.field-wrapper:focus-within label {
  font-size: 0.8rem;
  left: 1rem;
  padding: 0 0.28rem;
  top: 0;
}

.field-wrapper:focus-within label {
  color: #118f5b;
}

input {
  width: 100%;
  padding: 0.8rem 1.28rem;
  border-radius: 0.6rem;
  border: 2px solid #000;
  transition: all 0.2s ease-in-out;
}

input:focus {
  border: 2px solid #118f5b;
  outline: none;
}

/* Tăng padding phải khi có nút show mk */
input:has(~ button) {
  padding-right: 2.8rem;
}

.input-note {
  padding: 0 0.5rem;
  color: #666;
  font-size: 0.8rem;
}

button {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.4rem;
  margin-left: 0.4rem;

  position: absolute;
  right: 0.4rem;
}
</style>
