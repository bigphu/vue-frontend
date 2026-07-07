<script setup lang="ts">
import AuthLayout from '@/layouts/AuthLayout.vue'
import LoginForm from '@/components/auth/LoginForm.vue'

async function handleLogin(payload: { email: string; password: string }) {
  // gọi api blah blah blah
  console.log(payload)
}
</script>

<template>
  <AuthLayout>
    <template #header><h1>Sign in</h1></template>
    <LoginForm @submit-form="handleLogin" />
  </AuthLayout>
</template>
