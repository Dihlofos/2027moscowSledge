<script setup>
import Logos from '~/components/shared/Logos.vue'
import Container from '~/components/ui/Container.vue'
import Image from '~/components/ui/Image.vue'

defineProps({
  title: { type: String, required: true },
  organizersTitle: { type: String, required: true },
  organizers: { type: Array, required: true },
  logos: { type: Array, required: true },
})

</script>

<template>
  <section id="partners" class="partners" aria-labelledby="partners-title">
    <Container>
      <h2 class="partners__title">{{ organizersTitle }}</h2>
      <Logos :items="organizers" tiled />

      <h2 id="partners-title" class="partners__title partners__title--second">{{ title }}</h2>
      <ul class="partners__list" role="list">
        <li v-for="logo in logos" :key="logo.src" class="partners__tile">
          <component
            :is="logo.href ? 'a' : 'div'"
            :href="logo.href || undefined"
            :target="logo.href ? '_blank' : undefined"
            :rel="logo.href ? 'noopener noreferrer' : undefined"
            class="partners__content"
          >
            <Image
              class="partners__logo"
              :src="logo.src"
              :alt="logo.alt"
              :width="logo.width"
              :height="logo.height"
            />
          </component>
        </li>
      </ul>
    </Container>
  </section>
</template>

<style lang="scss">
.partners {
  position: relative;
  overflow: hidden;
  padding: 8.8rem 0;
  background-color: $section-background;
  color: $blue-200;
  text-align: center;

  @media (max-width: $tablet) {
    padding: 7rem 0 9rem;
  }

  @media (max-width: $mobile) {
    padding: 5.6rem 0 7rem;
  }
}

.partners__title {
  margin: 0 0 4.8rem;
  font: 700 4.8rem/1.1 $xmind;
  text-transform: uppercase;

  @media (max-width: $tablet) {
    margin-bottom: 3.2rem;
    font-size: 3.8rem;
  }

  @media (max-width: $mobile) {
    margin-bottom: 2.4rem;
    font-size: clamp(2.8rem, 8vw, 3.2rem);
  }
}

.partners__title--second {
  margin-top: 6.8rem;

  @media (max-width: $mobile) {
    margin-top: 4rem;
  }
}

.partners__list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1.6rem;
  width: min(100%, 79.2rem);
  margin: 0 auto;
  padding: 0;
  list-style: none;
}

.partners__tile {
  display: flex;
  flex: 0 1 calc((100% - 3.2rem) / 3);
  align-items: center;
  justify-content: center;
  min-width: 0;
  min-height: 13rem;
  padding: 1.5rem 2rem;
  border-radius: 1.2rem;
  background-color: $white;

  @media (max-width: $mobile) {
    flex-basis: calc((100% - 1.6rem) / 2);
    min-height: 8rem;
    padding: 1.5rem;
  }
}

.partners__content {
  display: flex;
  justify-content: center;
  width: 100%;
}

.partners__logo {
  display: block;
  width: 100%;
  height: 11rem;
  object-fit: contain;

  @media (max-width: $mobile) {
    height: 9rem;
  }
}
</style>
