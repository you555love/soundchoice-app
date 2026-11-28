<template>
  <q-page padding>
    <div class="q-mx-auto" style="max-width: 600px">
      <div class="text-h4 text-weight-bold q-mb-lg">My Profile</div>
      <div v-if="!authStore.user" class="row justify-center q-mt-xl">
        <q-spinner-dots color="primary" size="40px"></q-spinner-dots>
      </div>
      <div class="q-gutter-y-sm text-body1 text-purple-8">
        <div><strong>Username:</strong> {{ authStore.user.username }}</div>
        <div v-if="authStore.user.name"><strong>Name:</strong> {{ authStore.user.name }}</div>
        <div><strong>Role:</strong> {{ authStore.role }}</div>
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { useAuthStore } from '@/stores/auth-store'

const authStore = useAuthStore()
</script>
