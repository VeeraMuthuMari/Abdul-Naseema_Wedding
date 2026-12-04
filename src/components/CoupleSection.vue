<script setup>
import { wedding } from '../data/wedding'
</script>

<template>
  <section id="invitation" class="invitation-section section-shell reveal">
    <div class="section-kicker"><span></span> The Invitation <span></span></div>
    <p class="invitation-copy">{{ wedding.invitation }}</p>
    <h2 class="couple-names">
      <span>{{ wedding.groom }}</span>
      <i aria-label="and">&amp;</i>
      <span>{{ wedding.bride }}</span>
    </h2>
    <div class="flourish-divider" aria-hidden="true">
      <span></span><b>❧</b><i>✦</i><b>❧</b><span></span>
    </div>
    <p class="invitation-blessing">May Allah bless this union with love, joy and lasting happiness.</p>
    <a
      class="button button--download"
      href="/images/wedding-invitation.png"
      download="Abdul-Ajeez-Naseema-Parveen-Wedding-Invitation.png"
    >
      <svg viewBox="0 0 20 20" fill="none" aria-hidden="true">
        <path d="M10 3v9m0 0 3.5-3.5M10 12 6.5 8.5M4 13v3h12v-3" />
      </svg>
      <span>Download Invitation</span>
    </a>
  </section>

  <section class="couple-section reveal" aria-label="The happy couple">
    <div class="couple-frame">
      <div class="couple-frame__halo" aria-hidden="true"></div>
      <img
        :src="wedding.coupleImage"
        :alt="`${wedding.groom} and ${wedding.bride} in a traditional wedding portrait`"
        class="couple-illustration"
        width="520"
        height="520"
      />
      <span class="couple-frame__spark couple-frame__spark--one" aria-hidden="true">✦</span>
      <span class="couple-frame__spark couple-frame__spark--two" aria-hidden="true">✧</span>
    </div>
    <p class="couple-caption">Two hearts, one beautiful beginning</p>
  </section>
</template>
