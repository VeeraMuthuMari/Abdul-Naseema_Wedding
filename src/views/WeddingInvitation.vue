<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import CoupleSection from '../components/CoupleSection.vue'
import FamilyMessage from '../components/FamilyMessage.vue'
import InvitationHero from '../components/InvitationHero.vue'
import MusicControl from '../components/MusicControl.vue'
import VenueSection from '../components/VenueSection.vue'
import WeddingDetails from '../components/WeddingDetails.vue'
import { wedding } from '../data/wedding'

const menuOpen = ref(false)
let observer

function openInvitation() {
  document.querySelector('#invitation')?.scrollIntoView({ behavior: 'smooth' })
}

function closeMenu() {
  menuOpen.value = false
}

onMounted(() => {
  const targets = document.querySelectorAll('.reveal')
  if (!('IntersectionObserver' in window)) {
    targets.forEach((element) => element.classList.add('is-visible'))
    return
  }
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.14 },
  )
  targets.forEach((element) => observer.observe(element))
})

onUnmounted(() => observer?.disconnect())
</script>

<template>
  <header class="site-header">
    <a class="brand-mark" href="#top" aria-label="Back to invitation top" @click="closeMenu">
      <span class="brand-mark__icon" aria-hidden="true">✦</span>
      <span>{{ wedding.groom }} <i>&amp;</i> {{ wedding.bride }}</span>
    </a>
    <button
      class="nav-toggle"
      type="button"
      :aria-expanded="menuOpen"
      aria-controls="primary-navigation"
      :aria-label="menuOpen ? 'Close navigation menu' : 'Open navigation menu'"
      @click="menuOpen = !menuOpen"
    >
      <span></span><span></span>
    </button>
    <nav id="primary-navigation" class="site-nav" :class="{ 'site-nav--open': menuOpen }" aria-label="Main navigation">
      <a href="#invitation" @click="closeMenu">Invitation</a>
      <a href="#celebration" @click="closeMenu">The Day</a>
      <a href="#venue" @click="closeMenu">Venue</a>
    </nav>
  </header>

  <main id="top">
    <InvitationHero @open="openInvitation" />
    <CoupleSection />
    <WeddingDetails />
    <VenueSection />
    <FamilyMessage />
  </main>

  <footer class="site-footer">
    <div class="footer-mark" aria-hidden="true">۞</div>
    <p class="footer-names">{{ wedding.groom }} <span>&amp;</span> {{ wedding.bride }}</p>
    <p class="footer-date">{{ wedding.date }} <span>·</span> {{ wedding.day }}</p>
    <p class="footer-thanks">Thank you for being part of our story.</p>
    <p class="footer-copyright">Made with love by both families</p>
  </footer>

  <MusicControl :src="wedding.musicSrc" />
</template>
