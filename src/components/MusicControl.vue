<script setup>
import { onUnmounted, ref } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
})

const playing = ref(false)
const preferenceKey = 'wedding-music-preference'
const audio = new Audio(props.src)
audio.loop = true
audio.volume = 0.35
const savedPreference = ref(window.sessionStorage.getItem(preferenceKey))

async function toggleMusic() {
  if (playing.value) {
    audio.pause()
    playing.value = false
    savedPreference.value = 'off'
    window.sessionStorage.setItem(preferenceKey, savedPreference.value)
    return
  }
  try {
    await audio.play()
    playing.value = true
    savedPreference.value = 'on'
    window.sessionStorage.setItem(preferenceKey, savedPreference.value)
  } catch (error) {
    console.error('Unable to play the wedding music. Check the configured local audio asset.', error)
  }
}

onUnmounted(() => {
  audio.pause()
  audio.src = ''
})
</script>

<template>
  <button
    class="music-control"
    type="button"
    :aria-label="playing ? 'Pause background music' : 'Play background music'"
    :aria-pressed="playing"
    @click="toggleMusic"
  >
    <svg v-if="playing" viewBox="0 0 24 24" fill="none" aria-hidden="true">
      <path d="M9 5H6v14h3V5Zm9 0h-3v14h3V5Z" />
    </svg>
    <svg v-else viewBox="0 0 24 24" fill="none" aria-hidden="true">
      <path d="M9 5.5v13l10-6.5-10-6.5Z" />
      <path d="M5 8v8" />
    </svg>
    <span>{{ playing ? 'Music on' : savedPreference === 'on' ? 'Resume music' : 'Music off' }}</span>
  </button>
</template>
