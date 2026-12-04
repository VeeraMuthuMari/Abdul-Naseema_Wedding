<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'

const props = defineProps({
  target: { type: String, required: true },
})

const now = ref(Date.now())
const finished = computed(() => new Date(props.target).getTime() <= now.value)
let timer

const remaining = computed(() => {
  const difference = Math.max(0, new Date(props.target).getTime() - now.value)
  const days = Math.floor(difference / 86_400_000)
  const hours = Math.floor((difference % 86_400_000) / 3_600_000)
  const minutes = Math.floor((difference % 3_600_000) / 60_000)
  const seconds = Math.floor((difference % 60_000) / 1_000)
  return [
    { value: days, label: days === 1 ? 'Day' : 'Days' },
    { value: hours, label: 'Hours' },
    { value: minutes, label: 'Minutes' },
    { value: seconds, label: 'Seconds' },
  ]
})

onMounted(() => {
  if (finished.value) return
  timer = window.setInterval(() => {
    now.value = Date.now()
    if (finished.value) window.clearInterval(timer)
  }, 1000)
})

onUnmounted(() => window.clearInterval(timer))
</script>

<template>
  <div class="countdown-wrap">
    <div v-if="finished" class="countdown-finished" role="status">The celebration is underway</div>
    <div v-else class="countdown" role="timer" aria-label="Time remaining until the wedding">
      <div v-for="unit in remaining" :key="unit.label" class="countdown-unit">
        <Transition name="countdown-tick" mode="out-in">
          <span :key="unit.value" class="countdown-number">{{ String(unit.value).padStart(2, '0') }}</span>
        </Transition>
        <span class="countdown-label">{{ unit.label }}</span>
      </div>
    </div>
  </div>
</template>
