<script setup>
defineProps({
  hero: { type: Object, required: true },
  navigation: { type: Object, required: true },
  ui: { type: Object, required: true },
})

const scrolled = ref(false)

function onScroll() {
  scrolled.value = window.scrollY > 0
}

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
})
</script>

<template>
  <header class="header" :class="{ 'header--scrolled': scrolled }">
    <Container wide>
      <div class="header__inner">
        <NuxtLink v-if="scrolled" to="/" class="header__logo">
          <Image
            class="header__logo-image"
            :src="hero.images.title"
            :alt="hero.title"
            :width="92"
            :height="45"
            loading="eager"
          />
        </NuxtLink>
        <Navigation :navigation="navigation" :ui="ui" />
      </div>
    </Container>
  </header>
</template>

<style lang="scss" scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1020;
  background-color: transparent;
  transition: padding 250ms ease, background-color 250ms ease;
  padding: 2rem 0;
  @media (max-width: $tablet) {
    background-color: transparent;
    padding: 0;
  }
  @media (prefers-reduced-motion: reduce) {
    transition: none;
  }
  &--scrolled {
    background-color: $blue-200;
    padding: 1rem 0;
    @media (max-width: $tablet) {
      background-color: transparent;
      padding: 0;
      backdrop-filter: none;
      box-shadow: none;
    }
  }
  &__inner {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1.6rem;
    @media (max-width: $tablet) {
      justify-content: space-between;
      min-height: 0;
    }
  }
  &__logo {
    position: absolute;
    left: 0;
    display: block;
    flex-shrink: 0;
    @media (max-width: $tablet) {
      margin-top: 1rem;
    }
    @media (max-width: $mobile) {
      display: none;
    }
  }
  &__logo-image {
    display: block;
    width: 9.2rem;
    height: auto;
  }
}
</style>
