<template>
  <q-page class="flex flex-center bg-grey-2 q-pa-md">
    <q-card class="q-pa-lg shadow-5" style="width: 100%; max-width: 400px; border-radius: 12px">
      <div v-if="authStore.loading" class="column items-center justify-center q-pa-xl">
        <img
          src="@/assets/Catloading.gif"
          alt="Loading headphone reviews"
          style="width: 150px; height: 150px; object-fit: contain; border-radius: 12px"
        />
        <div class="text-caption text-grey-7 q-mt-sm">Loading reviews...</div>
      </div>
      <div v-else>
        <q-card-section class="text-center q-pb-none">
          <q-avatar
            size="64px"
            color="purple"
            text-color="yellow"
            icon="headphones"
            class="q-mb-md"
          />
          <div class="text-h5 text-weight-bold text-grey-9">Welcome Back</div>
          <div class="text-caption text-grey-6 q-mt-xs">Sign in to continue headphone reviews</div>
        </q-card-section>

        <q-card-section class="q-pt-md">
          <q-input
            v-model="username"
            label="Username"
            outlined
            dense
            lazy-ruless
            :rules="[(val) => !!val || 'Please enter your username']"
            @keyup.enter="onLogin"
          >
            <template v-slot:prepend>
              <q-icon name="person" color="purple" />
            </template>
          </q-input>

          <q-input
            v-model="password"
            type="password"
            label="Password"
            outlined
            dense
            lazy-rules
            :rules="[(val) => !!val || 'Please enter your password']"
            @keyup.enter="onLogin"
          >
            <template v-slot:prepend>
              <q-icon name="lock" color="purple" />
            </template>
          </q-input>

          <div class="q-mt-lg">
            <q-btn
              type="submit"
              color="purple"
              label="Login"
              class="full-width text-weight-bold"
              size="lg"
              unelevated
              @click="onLogin"
              :loading="authStore.loading"
              :disable="!username || !password"
            />
          </div>
        </q-card-section>

        <q-banner v-if="authStore.errorMessage" class="bg-red-1 text-negative q-mb-md"
          >{{ authStore.errorMessage }}
        </q-banner>
      </div>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth-store'
import { useQuasar } from 'quasar'

const route = useRoute()
const router = useRouter()
const $q = useQuasar()
const username = ref('')
const password = ref('')
const authStore = useAuthStore()
const roleName = {
  user: 'User',
  admin: 'Administrator',
}

const onLogin = async () => {
  try {
    await authStore.login(username.value, password.value)
    $q.notify({
      type: 'positive',
      icon: 'check_circle',
      message: `Welcome back, ${authStore.user.username}!`,
      caption: `Role: ${roleName[authStore.user.role] || authStore.user.role}`,
    })
    username.value = ''
    password.value = ''
    const redirectPath = route.query.redirect || '/reviews'
    router.push(redirectPath)
  } catch (error) {
    console.error(error)
  }
}
</script>
