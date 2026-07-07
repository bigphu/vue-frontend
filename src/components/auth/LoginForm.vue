<template>
  <form
    class="login-form"
    @submit.prevent="$emit('submit-form', { email: email, password: password })"
  >
    <BaseInput
      ref="emailInput"
      v-model.lazy="email"
      label="Email"
      type="email"
      note="Ex: email@example.com"
      required
    >
      <template #icon>
        <Pepicon name="letter" type="print" color="var(--brand)" size="xl" />
      </template>
    </BaseInput>

    <BaseInput v-model="password" label="Password" type="password" required autocomplete="off">
      <template #icon>
        <Pepicon name="lock-closed" type="print" color="var(--brand)" size="xl" />
      </template>
    </BaseInput>

    <BaseButton type="submit">Submit</BaseButton>
  </form>
</template>

<script setup lang="ts">
import { ref, onMounted, useTemplateRef } from 'vue'
import BaseButton from '@/components/ui/BaseButton.vue'
import BaseInput from '@/components/ui/BaseInput.vue'
import { Pepicon } from '@pepicons/vue'

const email = ref('')
const password = ref('')

// focus vào input email khi component được mount
const emailInput = useTemplateRef('emailInput')
onMounted(() => {
  emailInput.value!.focus()
})

const emit = defineEmits<{ 'submit-form': [payload: { email: string; password: string }] }>()
</script>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
  width: 100%;
}
</style>
