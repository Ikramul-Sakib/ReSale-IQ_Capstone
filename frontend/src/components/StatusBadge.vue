<script setup>
import { STATUS_LABELS } from '@/utils'

// Accept the status value to display its corresponding badge label.
defineProps({ status: { type: String, required: true } })
</script>

<template>
  <span class="badge" :class="`badge-${status}`">{{ STATUS_LABELS[status] || status }}</span>
</template>
