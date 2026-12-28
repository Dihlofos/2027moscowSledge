<script setup>
import EventBanner from '~/components/shared/EventBanner.vue'

defineProps({ hero: { type: Object, required: true } })
</script>

<template>
  <section class="hero" :aria-label="hero.title">
    <EventBanner :event="hero" landing>
      <div class="hero__actions">
        <a class="hero__program" :href="hero.program.href" v-anchor>{{ hero.program.label }}</a>
        <a class="hero__portal" :href="hero.portal.href" target="_blank" rel="noopener noreferrer">
          {{ hero.portal.prefix }} <u>{{ hero.portal.label }}</u>
        </a>
      </div>
    </EventBanner>
  </section>
</template>

<style lang="scss">
.hero__actions {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  margin-top: 4.1rem;

  @media (max-width: $mobile) {
    flex-direction: column;
    gap: 2rem;
    margin-top: 3.5rem;
  }
}

.hero__program {
  padding: 1.9rem 2.4rem;
  border-radius: 1.2rem;
  background: $cream;
  color: $red-200;
  font: 700 1.6rem/1.1 $finlandica-text;
  text-decoration: none;
  text-transform: uppercase;
}

.hero__portal {
  position: absolute;
  left: calc(50% + 17.8rem);
  width: 15.7rem;
  color: $white;
  font: 500 2rem/1 $finlandica-text;
  text-align: left;
  text-decoration: none;

  @media (max-width: $mobile) {
    position: static;
    text-align: center;
  }
}
</style>
