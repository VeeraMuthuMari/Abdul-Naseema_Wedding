<script setup>
import { wedding } from '../data/wedding'

function openWhatsApp(shareData) {
  const whatsappUrl = new URL('https://wa.me/')
  whatsappUrl.searchParams.set('text', `${shareData.text}`)
  window.open(whatsappUrl, '_blank', 'noopener,noreferrer')
}

function shareInvitation() {
  const url = new URL(window.location.href)
  url.hash = ''
  const shareData = {
    title: `${wedding.groom} & ${wedding.bride} — Wedding Invitation`,
    text: `With joy, we invite you to celebrate the wedding of ${wedding.groom} & ${wedding.bride} on ${wedding.date} at ${wedding.venue}, ${wedding.address}.\n${url.href}`,
    url: url.href,
  }

  if (navigator.share) {
    navigator.share(shareData).catch((error) => {
      if (error.name !== 'AbortError') {
        openWhatsApp(shareData)
      }
    })
    return
  }

  openWhatsApp(shareData)
}
</script>

<template>
  <section id="invitation" class="invitation-section section-shell reveal">
    <div class="section-kicker"><span></span> The Invitation <span></span></div>
    <p class="invitation-bismillah">{{ wedding.transliteration }}</p>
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
    <div class="invitation-actions">
      <a
        class="button button--download"
        :href="wedding.invitationImage"
        download="Abdul-Ajeez-Naseema-Parveen-Wedding-Invitation.png"
      >
        <svg viewBox="0 0 20 20" fill="none" aria-hidden="true">
          <path d="M10 3v9m0 0 3.5-3.5M10 12 6.5 8.5M4 13v3h12v-3" />
        </svg>
        <span>Download Invitation</span>
      </a>
      <button class="button button--share" type="button" @click="shareInvitation">
        <svg viewBox="0 0 20 20" fill="none" aria-hidden="true">
          <path d="M13.5 6.5 6.8 10m6.7 3.5-6.7-3.5m9.2-5a2 2 0 1 1-4 0 2 2 0 0 1 4 0ZM8 10a2 2 0 1 1-4 0 2 2 0 0 1 4 0Zm8 3.5a2 2 0 1 1-4 0 2 2 0 0 1 4 0Z" />
        </svg>
        <span>Share Invitation</span>
      </button>
    </div>
  </section>

  <section class="couple-section reveal" aria-label="Wedding invitation card preview">
    <div class="couple-frame">
      <div class="couple-frame__halo" aria-hidden="true"></div>
      <img
        :src="wedding.invitationImage"
        :alt="`Illustrated wedding invitation for ${wedding.groom} and ${wedding.bride}`"
        class="couple-illustration"
        width="750"
        height="982"
        loading="lazy"
        decoding="async"
      />
      <span class="couple-frame__spark couple-frame__spark--one" aria-hidden="true">✦</span>
      <span class="couple-frame__spark couple-frame__spark--two" aria-hidden="true">✧</span>
    </div>
    <p class="couple-caption">A keepsake of our celebration</p>
  </section>
</template>
