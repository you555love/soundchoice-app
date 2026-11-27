<template>
  <q-dialog
    :model-value="modelValue"
    persistent
    @update:model-value="(val) => emit('update:modelValue', val)"
  >
    <q-card style="width: 100%; max-width: 520px">
      <q-card-section class="row items-center">
        <div class="text-h6">{{ isEditing ? 'Edit Headphone Review' : 'Write a Review' }}</div>
        <q-space />
        <q-btn flat round dense icon="close" @click="closeDialog" />
      </q-card-section>

      <q-form @submit="onSubmit">
        <q-card-section class="q-gutter-md">
          <q-input
            v-model="form.name"
            label="Headphone / Earphone model"
            outlined
            dense
            lazy-rules
            :rules="[(val) => !!val || 'Please enter headphone model']"
          />

          <q-select
            v-model="form.category"
            :options="categoryOptions"
            label="Headphone type"
            outlined
            dense
            emit-value
            map-options
            :rules="[(val) => !!val || 'Please select headphone type']"
          />

          <div>
            <div class="text-body2 q-mb-xs">Sound & Overall Rating</div>
            <q-rating v-model="form.rating" size="28px" color="amber-8" />
            <span class="q-ml-sm text-caption">{{ form.rating }} / 5</span>
          </div>

          <q-input
            v-model="form.description"
            label="Sound signature & review"
            type="textarea"
            outlined
            autogrow
            lazy-rules
            :rules="[(val) => !!val || 'Please write your review']"
          />

          <q-input v-model="form.image" label="Image URL (optional)" outlined dense />
        </q-card-section>

        <q-card-actions align="right" class="q-pa-md">
          <q-btn flat label="Cancel" color="grey-7" @click="closeDialog" />
          <q-btn color="negative" unelevated label="Save Review" type="submit" :loading="saving" />
        </q-card-actions>
      </q-form>
    </q-card>
  </q-dialog>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false,
  },
  isEditing: {
    type: Boolean,
    default: false,
  },
  initialData: {
    type: Object,
    default: null,
  },
  categoryOptions: {
    type: Array,
    default: () => [],
  },
  saving: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['update:modelValue', 'submit'])

const emptyForm = () => ({
  name: '',
  rating: 5,
  category: props.categoryOptions[0]?.value || 'In-Ear (IEM)',
  description: '',
  image: '',
})

const form = ref(emptyForm())

watch(
  () => [props.modelValue, props.initialData, props.isEditing],
  ([isOpen]) => {
    if (!isOpen) return
    if (props.isEditing && props.initialData) {
      form.value = {
        name: props.initialData.name || '',
        rating: Number(props.initialData.rating) || 5,
        category: props.initialData.category || emptyForm().category,
        description: props.initialData.description || '',
        image: props.initialData.image || '',
      }
    } else {
      form.value = emptyForm()
    }
  },
  { immediate: true },
)

const closeDialog = () => {
  emit('update:modelValue', false)
}

const onSubmit = () => {
  emit('submit', { ...form.value })
}
</script>
