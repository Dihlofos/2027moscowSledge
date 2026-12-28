<script setup>
defineProps({ zones: { type: Object, required: true } })
</script>

<template>
  <section id="locations" class="zones" aria-labelledby="zones-title">
    <Image class="zones__left" src="/images/zones/decor-left.svg" />
    <Image class="zones__right" src="/images/zones/decor-right.svg" />
    <div class="zones__content">
      <h2 id="zones-title" class="zones__title">{{ zones.title }}</h2>
      <div class="zones__intro">
        <div>
          <h3 class="zones__heading">{{ zones.heading }}</h3>
          <p class="zones__location">
            <Image src="/images/pin.svg" width="24" height="24" />
            {{ zones.location }}
          </p>
        </div>
        <p class="zones__description">{{ zones.description }}</p>
      </div>
      <ul class="zones__activities">
        <li v-for="activity in zones.activities" :key="activity.title" class="zones__card">
          <h4 class="zones__name">{{ activity.title }}</h4>
          <p class="zones__details">{{ activity.description }}</p>
        </li>
      </ul>
      <ul class="zones__participants">
        <li v-for="person in zones.participants" :key="person.name" class="zones__participant">
          <div class="zones__portrait">
            <Image v-if="person.image" :src="person.image" class="zones__photo" />
          </div>
          {{ person.name }}
        </li>
      </ul>
    </div>
  </section>
</template>

<style lang="scss">
.zones {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  padding: 8.8rem 2rem 12rem;
  background: $blue-200;
  color: $white;

  @media (max-width: $tablet) {
    padding-block: 6rem 8rem;
  }
  @media (max-width: $mobile) {
    padding-block: 4.8rem 6rem;
  }
}

.zones__left {
  position: absolute;
  z-index: -1;
  top: -32.6rem;
  right: calc(50% + 48.6rem);
  width: 81.9rem;
  max-width: none;

  @media (max-width: $laptop) {
    right: calc(50% + 32rem);
  }
  @media (max-width: $mobile) {
    top: -16.5rem;
    right: 75%;
    width: 41.5rem;
  }
}

.zones__right {
  position: absolute;
  z-index: -1;
  bottom: -83.4rem;
  left: calc(50% - 8.3rem);
  width: 160.6rem;
  max-width: none;

  @media (max-width: $mobile) {
    bottom: -48rem;
    width: 92.4rem;
    left: 10%;
  }
}

.zones__content {
  max-width: 99.6rem;
  margin-inline: auto;
}

.zones__title {
  margin: 0 0 10rem;
  font: 700 6.8rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-align: center;
  text-transform: uppercase;

  @media (max-width: $tablet) {
    margin-bottom: 6rem;
    font-size: 5.2rem;
  }
  @media (max-width: $mobile) {
    margin-bottom: 4rem;
    font-size: 3.6rem;
  }
}

.zones__intro {
  display: flex;
  justify-content: space-between;
  gap: 2rem;

  @media (max-width: $mobile) {
    flex-direction: column;
  }
}

.zones__heading {
  margin: 0 0 0.6rem;
  font: 700 4rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-transform: uppercase;

  @media (max-width: $mobile) {
    font-size: 3rem;
  }
}

.zones__location {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin: 0;
  color: $ice;
  font: 700 2rem/1.1 $finlandica-text;
}

.zones__description {
  max-width: 44.8rem;
  margin: 0.3rem 0 0;
  font: 600 2rem/1.1 $finlandica-text;
}

.zones__activities {
  display: flex;
  gap: 1.6rem;
  margin: 6.8rem 0;
  padding: 0;
  list-style: none;

  @media (max-width: $mobile) {
    flex-direction: column;
    margin-block: 3.2rem;
  }
}

.zones__card {
  display: flex;
  flex: 1;
  flex-direction: column;
  justify-content: space-between;
  gap: 2rem;
  min-height: 18rem;
  padding: 2rem 10rem 2rem 2rem;
  border-radius: 2rem;
  background: $section-background;
  color: $ink;
  font: 500 2rem/1.19 $finlandica-text;

  @media (max-width: $tablet) {
    padding-right: 2rem;
  }
  @media (max-width: $mobile) {
    min-height: auto;
  }
}

.zones__name {
  margin: 0;
  color: $blue-200;
  font: 700 2.6rem/1.1 $xmind;
  letter-spacing: -0.015em;
}

.zones__details {
  margin: 0;
  white-space: pre-line;
}

.zones__participants {
  display: flex;
  flex-wrap: wrap;
  gap: 2.4rem;
  margin: 0 -0.2rem;
  padding: 0;
  list-style: none;

  @media (max-width: $mobile) {
    flex-wrap: nowrap;
    gap: 1.6rem;
    margin-inline: -2rem;
    overflow-x: auto;
    scroll-padding-inline: 2rem;
    scroll-snap-type: x proximity;
    scrollbar-width: none;

    &::-webkit-scrollbar {
      display: none;
    }
  }
}

.zones__participant {
  width: calc((100% - 9.6rem) / 5);
  font: 600 1.8rem/1.1 $finlandica-text;
  text-align: center;

  @media (max-width: $mobile) {
    flex: 0 0 calc((100% - 8.6rem) / 2);
    font-size: 1.6rem;
    scroll-snap-align: start;

    &:first-child {
      margin-left: 2rem;
    }
    &:last-child {
      margin-right: 2rem;
    }
  }
}

.zones__portrait {
  aspect-ratio: 1;
  margin-bottom: 1.6rem;
  overflow: hidden;
  border-radius: 50%;
  background: $blue-25;
}

.zones__photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
