<script setup lang="ts">
import { ref, watch, onBeforeUnmount } from 'vue'

interface Props {
  modelValue?: string
  delay?: number
  placeholder?: string
}

const props = withDefaults(defineProps<Props>(), {
  modelValue: '',
  delay: 300,
  placeholder: 'Пошук...',
})

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
  (e: 'change', value: string): void
}>()

const text = ref(props.modelValue)
let timer: number | undefined

const cancelTimer = () => {
  window.clearTimeout(timer)
  timer = undefined
}

const scheduleEmit = (value: string) => {
  cancelTimer()
  timer = window.setTimeout(() => {
    emit('update:modelValue', value)
    emit('change', value)
  }, props.delay)
}

watch(text, (next) => {
  if (next === props.modelValue) return
  scheduleEmit(next)
})

watch(
    () => props.modelValue,
    (next) => {
      if (next === text.value) return
      cancelTimer()
      text.value = next
    }
)

const clear = () => {
  cancelTimer()
  text.value = ''
  emit('update:modelValue', '')
  emit('change', '')
}

onBeforeUnmount(cancelTimer)
</script>

<template>
  <div class="search-field">
    <input
        v-model="text"
        type="text"
        :placeholder="props.placeholder"
    />
    <button
        v-if="text"
        type="button"
        aria-label="Очистити"
        @click="clear"
    >
      ×
    </button>
  </div>
</template>