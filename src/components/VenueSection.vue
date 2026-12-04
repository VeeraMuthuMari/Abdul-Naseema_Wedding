<script setup>
import { wedding } from '../data/wedding'
</script>

<template>
  <section id="venue" class="venue-section section-shell reveal">
    <div class="section-kicker"><span></span> Join Us <span></span></div>
    <h2 class="section-title">A place for our <em>beginning</em></h2>
    <div class="venue-card">
      <div class="venue-card__ornament" aria-hidden="true">۞</div>
      <div class="venue-icon" aria-hidden="true">
        <svg viewBox="0 0 32 32" fill="none">
          <path d="M25 13.3c0 7.1-9 15.2-9 15.2s-9-8.1-9-15.2a9 9 0 1 1 18 0Z" />
          <circle cx="16" cy="13" r="3.2" />
        </svg>
      </div>
      <p class="venue-label">The Wedding Venue</p>
      <h3>{{ wedding.venue }}</h3>
      <p class="venue-address">{{ wedding.address }}</p>
      <p class="venue-time">{{ wedding.day }}, {{ wedding.date }} <span>·</span> {{ wedding.time }}</p>
      <div class="venue-map">
        <iframe
          :src="wedding.mapEmbedUrl"
          title="Google Maps location for Thiruvalluvar Marriage Hall"
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
        ></iframe>
      </div>
      <a class="button button--outline" :href="wedding.mapsUrl" target="_blank" rel="noopener noreferrer">
        <span>Get Directions</span>
        <svg viewBox="0 0 20 20" fill="none" aria-hidden="true">
          <path d="M10 3.5v13M3.5 10h13M10 3.5l4 4M10 3.5l-4 4" />
        </svg>
      </a>
    </div>
  </section>
</template>
