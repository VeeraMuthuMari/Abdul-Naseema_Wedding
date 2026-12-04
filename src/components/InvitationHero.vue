<script setup>
import { ref } from 'vue'
import { wedding } from '../data/wedding'

const emit = defineEmits(['open'])
const opening = ref(false)

const petals = Array.from({ length: 14 }, (_, index) => ({
  left: `${(index * 37 + 8) % 100}%`,
  delay: `${(index % 7) * -1.7}s`,
  duration: `${12 + (index % 5) * 2}s`,
  size: `${7 + (index % 3) * 3}px`,
}))
const particles = Array.from({ length: 24 }, (_, index) => ({
  left: `${(index * 31 + 4) % 98}%`,
  top: `${(index * 17 + 8) % 92}%`,
  delay: `${index * -170}ms`,
}))

function open() {
  if (opening.value) return
  opening.value = true
  emit('open')
  window.setTimeout(() => {
    opening.value = false
  }, 520)
}
</script>

<template>
  <section class="hero" :class="{ 'hero--opening': opening }" aria-labelledby="hero-title">
    <div class="hero-pattern" aria-hidden="true"></div>
    <div class="hero-crescent" aria-hidden="true"></div>
    <div class="hero-lantern hero-lantern--left" aria-hidden="true">
      <span></span><i>۞</i>
    </div>
    <div class="hero-lantern hero-lantern--right" aria-hidden="true">
      <span></span><i>۞</i>
    </div>
    <div class="hero-glow hero-glow--one" aria-hidden="true"></div>
    <div class="hero-glow hero-glow--two" aria-hidden="true"></div>
    <div class="particle-field" aria-hidden="true">
      <i
        v-for="(particle, index) in particles"
        :key="index"
        class="gold-particle"
        :style="{ left: particle.left, top: particle.top, animationDelay: particle.delay }"
      ></i>
    </div>
    <div class="petal-field" aria-hidden="true">
      <i
        v-for="(petal, index) in petals"
        :key="index"
        class="floating-petal"
        :style="{
          left: petal.left,
          animationDelay: petal.delay,
          animationDuration: petal.duration,
          width: petal.size,
          height: `${Number.parseInt(petal.size) * 1.5}px`,
        }"
      ></i>
    </div>

    <div class="hero-frame">
      <div class="hero-frame__corner hero-frame__corner--tl"></div>
      <div class="hero-frame__corner hero-frame__corner--tr"></div>
      <div class="hero-frame__corner hero-frame__corner--bl"></div>
      <div class="hero-frame__corner hero-frame__corner--br"></div>

      <div class="hero-content">
        <div class="bismillah" lang="ar" dir="rtl">{{ wedding.arabicBlessing }}</div>
        <div class="mini-ornament" aria-hidden="true"><span></span><i>✦</i><span></span></div>
        <p class="hero-eyebrow">{{ wedding.transliteration }}</p>
        <h1 id="hero-title" class="hero-title">A Wedding<br /><em>Invitation</em></h1>
        <p class="hero-intro">In the name of Allah, the Most Merciful</p>
        <div class="hero-names">
          <span>{{ wedding.groom }}</span>
          <i aria-hidden="true">&amp;</i>
          <span>{{ wedding.bride }}</span>
        </div>
        <p class="hero-date">{{ wedding.date }} <span>·</span> {{ wedding.day }}</p>
        <button class="button button--gold hero-button" type="button" :disabled="opening" @click="open">
          <span>{{ opening ? 'Opening...' : 'Open Your Invitation' }}</span><span class="button-arrow" aria-hidden="true">↓</span>
        </button>
      </div>
      <div class="hero-stamp" aria-hidden="true"><span>With<br />love</span><i>✦</i></div>
    </div>
    <div class="hero-scroll" aria-hidden="true"><span></span>Scroll to discover</div>
  </section>
</template>
