<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  email: '',
  password: '',
})

const submit = () => {
  form.post('/login')
}
</script>

<template>
  <form @submit.prevent="submit">
    <h1>登入</h1>

    <input v-model="form.email" placeholder="Email" />
    <input type="password" v-model="form.password" placeholder="密碼" />

    <button :disabled="form.processing">登入</button>

    <div v-if="form.errors">
      <div v-for="(error, key) in form.errors" :key="key">
        {{ error }}
      </div>
    </div>
  </form>
</template>
