<script setup>
import { usePage } from '@inertiajs/vue3'
const page = usePage();
</script>
<template>
  <div>
    <h1>{{ page.props.message }}</h1>
  </div>
</template>
