<template>
  <q-page class="bg-grey-1">
    <div class="q-px-md q-py-xl" style="max-width: 1200px; margin: 0 auto">
      <div class="row items-center justify-between q-mb-lg">
        <div class="col-12 col-sm-auto">
          <div class="text-overline text-purple text-weight-bold" style="letter-spacing: 2px">
            AUDIO & HEADPHONE COMMUNITY
          </div>
          <div class="text-h4 text-weight-bold text-dark">Headphone Reviews</div>
          <div class="text-caption text-grey-7">
            Share sound impressions, tuning notes, and recommendations for your next pair.
          </div>
        </div>

        <div class="col-auto q-mt-md q-mt-sm-none row items-center q-gutter-sm">
          <q-badge color="yellow-14" text-color="purple" class="q-pa-sm" style="font-size: 13px">
            {{ filteredReviews.length }} REVIEWS
          </q-badge>
          <q-btn
            v-if="authStore.isAuthenticated"
            color="purple"
            rounded
            size="md"
            unelevated
            no-caps
            icon="add"
            label="Write a Review"
            @click="openCreateDialog"
          />
          <q-btn v-else outline color="purple" no-caps label="Login to Review" to="/login" />
        </div>
      </div>

      <div class="q-mb-md">
        <q-input
          v-model="searchText"
          outlined
          rounded
          dense
          clearable
          bg-color="white"
          placeholder="Search headphone model or sound notes..."
        >
          <template v-slot:prepend>
            <q-icon name="search" color="purple" />
          </template>
        </q-input>
      </div>

      <div class="row items-center q-gutter-sm q-mb-lg">
        <q-chip
          v-for="category in categories"
          :key="category.name"
          clickable
          :outline="selectedCategory !== category.name"
          :color="selectedCategory === category.name ? category.color : 'grey-7'"
          :text-color="selectedCategory === category.name ? 'white' : 'grey-8'"
          @click="selectedCategory = category.name"
        >
          {{ category.name }}
        </q-chip>
      </div>

      <div v-if="loading" class="column items-center justify-center q-pa-xl">
        <img
          src="@/assets/Catloading.gif"
          alt="Loading headphone reviews"
          style="width: 120px; height: 120px; object-fit: contain; border-radius: 12px"
        />
        <div class="text-caption text-grey-7 q-mt-sm">Loading reviews...</div>
      </div>

      <q-banner v-else-if="errorMessage" class="bg-red-1 text-negative q-mb-md" rounded>
        {{ errorMessage }}
        <template v-slot:action>
          <q-btn flat color="negative" label="Retry" @click="fetchReviews" />
        </template>
      </q-banner>

      <div v-else-if="filteredReviews.length > 0" class="row q-col-gutter-md">
        <div v-for="review in filteredReviews" :key="review.id" class="col-12 col-sm-6">
          <HeadphoneCard
            :review="review"
            :can-edit="canEdit(review)"
            :is-admin="isAdmin"
            :fallback-image="fallbackImage"
            @edit="openEditDialog"
            @delete="confirmDeleteReview"
          />
        </div>
      </div>

      <div v-else>
        <q-card flat bordered class="bg-white text-center q-pa-xl">
          <q-icon name="headphones" size="40px" color="grey-5" />
          <div class="text-h6 text-grey-6 q-mt-md">No headphone reviews found.</div>
          <div class="text-grey-6 q-mt-sm">Try another search keyword or headphone category.</div>
        </q-card>
      </div>

      <div class="text-center q-mt-xl text-grey-6">
        <q-icon name="headphones" size="20px" />
        <div class="text-caption q-mt-sm">Headphone REVIEW - Share Your Favorite Headphones</div>
      </div>
    </div>

    <HeadphoneFormDialog
      v-model="dialogOpen"
      :is-editing="isEditing"
      :initial-data="editingReview"
      :category-options="categoryOptions"
      :saving="saving"
      @submit="saveReview"
    />
  </q-page>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useQuasar } from 'quasar'
import { api } from '@/boot/axios'
import { useAuthStore } from '@/stores/auth-store'
import HeadphoneCard from '@/components/HeadphoneCard.vue'
import HeadphoneFormDialog from '@/components/HeadphoneformDialog.vue'
const $q = useQuasar()
const authStore = useAuthStore()

const reviews = ref([])
const loading = ref(false)
const saving = ref(false)
const errorMessage = ref('')
const searchText = ref('')
const selectedCategory = ref('ทั้งหมด')

const dialogOpen = ref(false)
const isEditing = ref(false)
const editingId = ref(null)
const editingReview = ref(null)

const fallbackImage =
  'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=400&q=80'

const categories = [
  { name: 'ทั้งหมด', color: 'purple' },
  { name: 'In-Ear (IEM)', color: 'red-7' },
  { name: 'Earbud', color: 'grey-7' },
  { name: 'Over-Ear', color: 'amber-8' },
  { name: 'Wireless / TWS', color: 'dark' },
]

const categoryOptions = categories.slice(1).map((category) => ({
  label: category.name,
  value: category.name,
}))

const currentUsername = computed(() => authStore.user?.username || authStore.user?.user || '')
const isAdmin = computed(() => String(authStore.role || '').toLowerCase() === 'admin')

const canEdit = (review) => {
  if (!authStore.isAuthenticated) return false
  if (isAdmin.value) return true

  return (
    currentUsername.value &&
    String(review.user || '').toLowerCase() === String(currentUsername.value).toLowerCase()
  )
}

const fetchReviews = async () => {
  loading.value = true
  errorMessage.value = ''
  try {
    const response = await api.get('/reviews')
    reviews.value = Array.isArray(response.data) ? response.data : []
  } catch (error) {
    console.error('Failed to fetch reviews:', error)
    errorMessage.value = 'ไม่สามารถโหลดข้อมูลรีวิวจาก API ได้ กรุณาลองใหม่อีกครั้ง'
  } finally {
    loading.value = false
  }
}

const openCreateDialog = () => {
  isEditing.value = false
  editingId.value = null
  editingReview.value = null
  dialogOpen.value = true
}

const openEditDialog = (review) => {
  isEditing.value = true
  editingId.value = review.id
  editingReview.value = review
  dialogOpen.value = true
}

const saveReview = async (formData) => {
  if (!authStore.isAuthenticated || !currentUsername.value) {
    $q.notify({ type: 'warning', message: 'กรุณาเข้าสู่ระบบก่อนเขียนรีวิว' })
    return
  }

  const oldReview = isEditing.value
    ? reviews.value.find((review) => String(review.id) === String(editingId.value))
    : null

  if (isEditing.value && (!oldReview || !canEdit(oldReview))) {
    $q.notify({ type: 'warning', message: 'คุณไม่มีสิทธิ์แก้ไขรีวิวนี้' })
    return
  }

  saving.value = true
  const reviewData = {
    user: oldReview ? oldReview.user : currentUsername.value,
    name: formData.name,
    rating: Number(formData.rating),
    category: formData.category,
    description: formData.description,
    image: formData.image || fallbackImage,
  }

  try {
    if (isEditing.value) {
      await api.put(`/reviews/${editingId.value}`, reviewData)
      $q.notify({ type: 'positive', message: 'แก้ไขรีวิวเรียบร้อยแล้ว' })
    } else {
      await api.post('/reviews', reviewData)
      $q.notify({ type: 'positive', message: 'เพิ่มรีวิวเรียบร้อยแล้ว' })
    }

    dialogOpen.value = false
    editingReview.value = null
    await fetchReviews()
  } catch (error) {
    console.error('Save review failed:', error)
    $q.notify({
      type: 'negative',
      message: error.response?.data?.message || error.message || 'ไม่สามารถบันทึกรีวิวได้',
    })
  } finally {
    saving.value = false
  }
}

const confirmDeleteReview = (review) => {
  if (!authStore.isAuthenticated || !isAdmin.value) {
    $q.notify({ type: 'warning', message: 'เฉพาะ Admin เท่านั้นที่ลบรีวิวได้' })
    return
  }

  $q.dialog({
    title: 'ยืนยันการลบรีวิว',
    message: `ต้องการลบรีวิว "${review.name}" ใช่หรือไม่?`,
    cancel: { label: 'ยกเลิก', flat: true },
    ok: { label: 'ลบรีวิว', color: 'negative' },
    persistent: true,
  }).onOk(async () => {
    try {
      await api.delete(`/reviews/${review.id}`)
      $q.notify({ type: 'positive', message: 'ลบรีวิวเรียบร้อยแล้ว' })
      await fetchReviews()
    } catch (error) {
      console.error('Delete review failed:', error)
      $q.notify({
        type: 'negative',
        message: error.response?.data?.message || 'ไม่สามารถลบรีวิวได้',
      })
    }
  })
}

onMounted(fetchReviews)

const filteredReviews = computed(() => {
  return reviews.value.filter((review) => {
    const search = (searchText.value || '').toLowerCase()
    const name = (review.name || '').toLowerCase()
    const description = (review.description || '').toLowerCase()
    const matchSearch = name.includes(search) || description.includes(search)
    const matchCategory =
      selectedCategory.value === 'ทั้งหมด' || review.category === selectedCategory.value
    return matchSearch && matchCategory
  })
})
</script>
