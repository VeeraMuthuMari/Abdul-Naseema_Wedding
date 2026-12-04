<script setup>
import CountdownTimer from './CountdownTimer.vue'
import { wedding } from '../data/wedding'
</script>

<template>
  <section id="celebration" class="details-section">
    <div class="details-pattern" aria-hidden="true"></div>
    <div class="section-shell reveal">
      <div class="section-kicker section-kicker--light"><span></span> A Day to Remember <span></span></div>
      <h2 class="details-heading">A promise, a prayer, <em>a lifetime</em></h2>
      <div class="details-grid">
        <article class="detail-card">
          <span class="detail-card__icon" aria-hidden="true">✦</span>
          <p class="detail-card__label">The Date</p>
          <h3>{{ wedding.date }}</h3>
          <p>{{ wedding.day }}</p>
        </article>
        <article class="detail-card">
          <span class="detail-card__icon" aria-hidden="true">◷</span>
          <p class="detail-card__label">The Time</p>
          <h3>{{ wedding.time }}</h3>
          <p>Wedding Ceremony</p>
        </article>
        <article class="detail-card detail-card--venue">
          <span class="detail-card__icon" aria-hidden="true">⌖</span>
          <p class="detail-card__label">The Venue</p>
          <h3>{{ wedding.venue }}</h3>
          <p>{{ wedding.address }}</p>
        </article>
      </div>
      <div class="gold-rule" aria-hidden="true"><span>✦</span></div>
      <p class="countdown-note">Until our celebration begins</p>
      <CountdownTimer :target="wedding.countdownTarget" />
    </div>
  </section>
</template>
