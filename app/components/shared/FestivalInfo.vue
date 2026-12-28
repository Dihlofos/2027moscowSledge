<script setup>
import AboutSection from '~/components/sections/AboutSection.vue'
import MapSection from '~/components/sections/MapSection.vue'

defineProps({
  about: { type: Object, required: true },
  map: { type: Object, required: true },
})
</script>

<template>
  <div class="festival-info">
    <Image class="festival-info__background" src="/images/about/bg.svg" alt="" />
    <AboutSection :about="about" />
    <MapSection :map="map" />
  </div>
</template>

<style lang="scss">
.festival-info {
  position: relative;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  gap: 20.8rem;
  padding: 8.8rem 0 12.5rem;
  background: $red-100;
  color: $white;

  @media (max-width: $tablet) {
    gap: 10rem;
    padding-block: 6rem 8rem;
  }

  @media (max-width: $mobile) {
    gap: 6.4rem;
    padding-block: 4.8rem 6rem;
  }
}

.festival-info__background {
  position: absolute;
  inset: 0;
  z-index: -1;
  width: 100%;
  height: 100%;
  object-fit: cover;
  pointer-events: none;
}
</style>
