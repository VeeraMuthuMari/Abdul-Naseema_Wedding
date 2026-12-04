<script setup>
import { wedding } from '../data/wedding'
</script>

<template>
  <section class="family-section reveal">
    <div class="family-ornament family-ornament--top" aria-hidden="true">❧</div>
    <div class="family-inner">
      <div class="section-kicker section-kicker--light"><span></span> From Our Families <span></span></div>
      <p class="family-quote">“{{ wedding.closing }}”</p>
      <div class="mini-ornament mini-ornament--light" aria-hidden="true"><span></span><i>✦</i><span></span></div>
      <p class="family-signoff">{{ wedding.signoff }}</p>
    </div>
    <div class="family-ornament family-ornament--bottom" aria-hidden="true">❧</div>
  </section>
</template>
