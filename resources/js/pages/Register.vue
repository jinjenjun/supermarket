<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  name: '',
  email: '',
  password: '',
  password_confirmation: '',
})

const submit = () => {
  form.post('/register')
}
</script>

<template>
  <form @submit.prevent="submit">
    <h1>註冊</h1>

    <input v-model="form.name" placeholder="姓名" />
    <input v-model="form.email" placeholder="Email" />
    <input type="password" v-model="form.password" placeholder="密碼" />
    <input type="password" v-model="form.password_confirmation" placeholder="確認密碼" />

    <button :disabled="form.processing">註冊</button>

    <div v-if="form.errors">
      <div v-for="(error, key) in form.errors" :key="key">
        {{ error }}
      </div>
    </div>
  </form>
</template>
