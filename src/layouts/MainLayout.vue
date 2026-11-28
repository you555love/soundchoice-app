<template>
  <q-layout view="hHh lpR fFf" class="bg-grey-1">
    <q-header class="bg-white text-dark">
      <q-toolbar class="q-px-lg" style="min-height: 80px; border-bottom: 1px solid #eee">
        <q-avatar color="purple" text-color="yellow" icon="headphones" size="44px" />
        <div class="row items-center q-gutter-sm">
          <div>
            <div
              style="
                padding-left: 16px;
                color: purple;
                font-size: 22px;
                font-weight: 900;
                letter-spacing: 1px;
              "
            >
              SOUNDCHOICE
            </div>
            <div style="padding-left: 16px; color: #777; font-size: 9px">
              HEADPHONE REVIEW COMMUNITY
            </div>
          </div>
        </div>

        <q-space />
        <div class="row items-center gt-sm">
          <q-btn flat no-caps label="REVIEWS" to="/reviews" />
          <q-btn flat no-caps label="GEAR GUIDE" to="/menu" />
          <q-btn flat no-caps label="ABOUT US" to="/about" />
        </div>
        <q-btn flat round dense icon="menu" class="lt-md">
          <q-menu auto-close anchor="bottom right" self="top right">
            <q-list style="min-width: 180px">
              <q-item clickable to="/reviews">
                <q-item-section>REVIEWS</q-item-section>
              </q-item>
              <q-item clickable to="/menu">
                <q-item-section>GEAR GUIDE</q-item-section>
              </q-item>
              <q-item clickable to="/about">
                <q-item-section>ABOUT US</q-item-section>
              </q-item>
              <q-item v-if="!authStore.isAuthenticated" clickable to="/login">
                <q-item-section>LOGIN</q-item-section>
              </q-item>
            </q-list>
          </q-menu>
        </q-btn>
        <q-space />

        <q-btn
          v-if="authStore.isAuthenticated"
          flat
          rounded
          no-caps
          color="purple"
          icon="person"
          to="/profile"
          class="q-mr-xs"
        />
        <q-btn
          v-if="!authStore.isAuthenticated"
          unelevated
          rounded
          color="purple"
          label="LOGIN"
          no-caps
          to="/login"
        />
        <q-btn
          v-else
          unelevated
          rounded
          outline
          color="negative"
          label="LOGOUT"
          no-caps
          @click="confirmLogout = true"
        />
      </q-toolbar>
    </q-header>
    <q-page-container>
      <router-view />
    </q-page-container>
    <footer class="full-width bg-white q-py-xl q-px-lg" style="border-top: 1px solid #f0f0f0">
      <div class="q-mx-auto text-left" style="max-width: 1100px">
        <div class="row items-center q-gutter-md q-mb-lg">
          <div
            class="flex flex-center text-weight-bolder bg-white text-yellow-14"
            style="width: 48px; height: 48px; border-radius: 50%; border: 4px solid purple"
          >
            <q-icon name="headphones" size="24px" />
          </div>
          <span class="text-h5 text-weight-bolder" style="letter-spacing: 1px">SoundChoice</span>
        </div>

        <h3 class="text-h6 text-weight-bold q-mt-none q-mb-sm">SoundChoice Audio Community</h3>
        <p class="text-body1 text-grey-8 q-ma-none" style="line-height: 1.7">
          In-Ear (IEM), Earbud, Over-Ear & Wireless Reviews<br />
          แบ่งปันรีวิวความประทับใจเรื่องเสียงของหูฟัง <br />
        </p>
      </div>
    </footer>
  </q-layout>

  <q-dialog v-model="confirmLogout" persistent>
    <q-card style="min-width: 300px">
      <q-card-section class="row items-center">
        <q-icon name="warning" color="orange" size="40px" class="q-mr-md" />
        <div>
          <div class="text-h6">Confirm</div>
          <div class="text-body2">Are you sure you want to logout?</div>
        </div>
      </q-card-section>
      <q-card-actions align="right">
        <q-btn label="Cancel" color="grey" v-close-popup />
        <q-btn unelevated label="Logout" color="red" @click="onLogout" />
      </q-card-actions>
    </q-card>
  </q-dialog>
</template>

<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth-store'
import { ref } from 'vue'

const router = useRouter()
const authStore = useAuthStore()
const confirmLogout = ref(false)

const onLogout = () => {
  authStore.logout()
  router.push('/menu')
  confirmLogout.value = false
}
</script>
