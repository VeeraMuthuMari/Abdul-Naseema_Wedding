<script setup>
import CountdownTimer from './CountdownTimer.vue'
import { wedding } from '../data/wedding'
</script>

<template>
  <section id="celebration" class="details-section">
    <div class="details-pattern" aria-hidden="true"></div>
    <div class="section-shell reveal">
      <div class="section-kicker section-kicker--light"><span></span> Save the Date <span></span></div>
      <p class="details-date">{{ wedding.date }}</p>
      <p class="details-day">{{ wedding.day }} <span>·</span> {{ wedding.time }}</p>
      <div class="gold-rule" aria-hidden="true"><span>✦</span></div>
      <CountdownTimer :target="wedding.countdownTarget" />
      <p class="countdown-note">The celebration begins in</p>
    </div>
  </section>
</template>
