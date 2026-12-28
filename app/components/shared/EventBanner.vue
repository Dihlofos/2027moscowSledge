<script setup>
import Logos from '~/components/shared/Logos.vue'

defineProps({
  event: { type: Object, required: true },
  landing: { type: Boolean, default: false },
})
</script>

<template>
  <div class="event-banner" :class="{ 'event-banner--landing': landing }">
    <div class="event-banner__art" aria-hidden="true">
      <Image class="event-banner__background" :src="event.images.background" loading="eager" fetchpriority="high" />
      <Image class="event-banner__background event-banner__background--pattern" :src="event.images.pattern" loading="eager" />
      <Image class="event-banner__left" :src="event.images.left" loading="eager" />
      <Image class="event-banner__right" :src="event.images.right" loading="eager" />
      <Image class="event-banner__corner event-banner__corner--top" :src="event.images.left" loading="eager" />
    </div>
    <Image class="event-banner__corner event-banner__corner--bottom" :src="event.images.left" loading="eager" />

    <div class="event-banner__content">
      <Logos :items="event.logos" mobile-compact />
      <h1 class="event-banner__title">
        <Image :src="event.images.title" :alt="event.title" width="577" height="284" loading="eager" />
      </h1>
      <p class="event-banner__description">{{ event.description }}</p>
      <div class="event-banner__details">
        <time class="event-banner__date" :datetime="event.dateISO">
          <span class="event-banner__day">{{ event.day }}</span>
          <span>{{ event.month }}<br />{{ event.year }}</span>
        </time>
        <p class="event-banner__venue">{{ event.venue }}</p>
        <p class="event-banner__entry">{{ event.admission }}<br />{{ event.age }}</p>
      </div>
      <slot />
    </div>
  </div>
</template>

<style lang="scss">
.event-banner {
  position: relative;
  isolation: isolate;
  display: flex;
  flex: 1;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  padding: 6.9rem 2rem 4.1rem;
  background: $blue-100;
  color: $white;

  @media (max-width: $tablet) {
    padding-block: 6rem;
  }
  @media (max-width: $mobile) {
    padding-block: 11.1rem 5.2rem;
  }
}

.event-banner--landing {
  padding-block: 11.9rem 9.7rem;

  @media (max-width: $mobile) {
    padding-block: 8rem 5.2rem;
  }
}

.event-banner__art {
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
}

.event-banner__background {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;

  &--pattern {
    mix-blend-mode: multiply;
  }
}

.event-banner__left {
  position: absolute;
  top: calc(50% - 62.4rem);
  left: calc(50% - 170rem);
  width: 142.2rem;
  max-width: none;

  @media (max-width: $laptop) {
    left: calc(50% - 174rem);
  }
  @media (max-width: $mobile) {
    top: auto;
    right: calc(50% - 4.4rem);
    bottom: -43rem;
    left: auto;
    width: 79.5rem;
    transform: rotate(-24deg);
    transform-origin: 63% 35%;
  }
}

.event-banner--landing .event-banner__left {
  top: calc(50% - 46.4rem);
  transform: translateX(3rem) rotate(-18.5deg);

  @media (max-width: $mobile) {
    top: auto;
    transform: none;
  }
}

.event-banner__right {
  position: absolute;
  right: -79.7rem;
  bottom: -23.6rem;
  width: 165.9rem;
  max-width: none;

  @media (max-width: $wide) {
    mask-image: linear-gradient(to right, transparent calc(116rem - 50vw), $black calc(148rem - 50vw));
  }
  @media (max-width: $tablet) {
    mask-image: linear-gradient(to right, transparent 70rem, $black 86rem);
  }
  @media (max-width: $mobile) {
    display: none;
  }
}

.event-banner__corner {
  display: none;
  position: absolute;
  max-width: none;

  @media (max-width: $mobile) {
    display: block;
  }
}

.event-banner__corner--top {
  top: -30.3rem;
  right: -30.5rem;
  width: 61rem;
}

.event-banner__corner--bottom {
  right: -44.5rem;
  bottom: -56.5rem;
  z-index: 1;
  width: 79.5rem;
  pointer-events: none;
}

.event-banner__content {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: min(100%, 96.2rem);
  text-align: center;

  @media (max-width: $mobile) {
    width: min(100%, 40rem);
  }
}

.event-banner__title {
  width: min(100%, 57.7rem);
  margin: 3.8rem 0 0;

  @media (max-width: $mobile) {
    margin-top: 5rem;
  }
}

.event-banner--landing .event-banner__title {
  margin-top: 3.7rem;

  @media (max-width: $mobile) {
    margin-top: 5rem;
  }
}

.event-banner__description {
  width: min(100%, 43.2rem);
  margin: 4.6rem 0 0;
  font: 700 2.4rem/1.29 $xmind;
  text-transform: uppercase;

  @media (max-width: $mobile) {
    margin-top: 2.4rem;
    font-size: min(2.25rem, 6vw);
  }
}

.event-banner--landing .event-banner__description {
  margin-top: 3rem;

  @media (max-width: $mobile) {
    margin-top: 2.4rem;
  }
}

.event-banner__details {
  position: absolute;
  top: 32.6rem;
  inset-inline: 0;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  font: 700 2.4rem/1.15 $xmind;
  text-transform: uppercase;

  @media (max-width: $tablet) {
    position: static;
    width: 100%;
    margin-top: 2.8rem;
  }
  @media (max-width: $mobile) {
    font-size: min(2rem, 5.33vw);
  }
}

.event-banner--landing .event-banner__details {
  top: 29.5rem;
  inset-inline: 1.7rem;
}

.event-banner__date {
  position: absolute;
  bottom: 10.2rem;
  left: 0;
  display: flex;
  align-items: center;
  gap: 0.8rem;
  text-align: left;

  @media (max-width: $tablet) {
    position: static;
    gap: 0.6rem;
  }
}

.event-banner--landing .event-banner__date {
  top: 19.3rem;
  bottom: auto;
  left: 6.8rem;
}

.event-banner__day {
  font-size: 6.4rem;
  line-height: 0.74;

  @media (max-width: $mobile) {
    font-size: min(4.8rem, 12.8vw);
  }
}

.event-banner__venue {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin: 0;

  &::before {
    content: '';
    width: 1.6rem;
    height: 2rem;
    background: $white;
    clip-path: polygon(50% 100%, 8% 54%, 0 37%, 5% 20%, 23% 5%, 50% 0, 77% 5%, 95% 20%, 100% 37%, 92% 54%, 50% 100%, 50% 55%, 73% 42%, 73% 27%, 50% 17%, 27% 27%, 27% 42%, 50% 55%);
  }

  @media (max-width: $mobile) {
    display: none;
  }
}

.event-banner__entry {
  margin: 0;
  text-align: right;
  line-height: 1.3;

  @media (max-width: $mobile) {
    line-height: 1.15;
  }
}
</style>
