<template>
  <q-card flat bordered class="bg-white full-height">
    <q-card-section class="q-pa-md">
      <div class="row items-center justify-between q-mb-sm">
        <div class="row items-center q-gutter-xs">
          <q-badge color="blue-6">ID: {{ review.id }}</q-badge>
          <q-badge color="purple-6"> {{ review.user }}</q-badge>
        </div>

        <div class="row items-center q-gutter-xs">
          <q-btn v-if="canEdit" flat round dense color="primary" icon="edit" @click="onEdit">
            <q-tooltip>Edit review</q-tooltip>
          </q-btn>

          <q-btn v-if="isAdmin" flat round dense color="negative" icon="delete" @click="onDelete">
            <q-tooltip>Delete review (Admin)</q-tooltip>
          </q-btn>
        </div>
      </div>

      <div class="row no-wrap items-start q-gutter-md">
        <q-img
          :src="review.image || fallbackImage"
          :alt="review.name"
          spinner-color="primary"
          spinner-size="64px"
          fit="cover"
          style="width: 110px; min-width: 110px; height: 110px; border-radius: 8px"
        />

        <div class="col">
          <div class="text-subtitle1 text-weight-bold text-dark" style="line-height: 1.3">
            {{ review.name }}
          </div>

          <div class="row items-center q-mt-xs q-mb-sm">
            <q-icon name="star" color="amber-8" size="18px" />
            <span class="text-weight-bold q-ml-xs">{{ review.rating }}</span>
            <span class="text-grey-6 q-ml-xs text-caption">/ 5</span>
          </div>

          <div class="text-body2 text-grey-7">{{ review.description }}</div>

          <div class="q-mt-sm">
            <q-badge color="grey-2" text-color="grey-8">{{ review.category }}</q-badge>
          </div>
        </div>
      </div>
    </q-card-section>
  </q-card>
</template>
<script setup>
const props = defineProps({
  review: {
    type: Object,
    required: true,
  },
  canEdit: {
    type: Boolean,
    default: false,
  },
  isAdmin: {
    type: Boolean,
    default: false,
  },
  fallbackImage: {
    type: String,
    default:
      'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=400&q=80',
  },
})

const emit = defineEmits(['edit', 'delete'])

const onEdit = () => {
  emit('edit', props.review)
}

const onDelete = () => {
  emit('delete', props.review)
}
</script>
