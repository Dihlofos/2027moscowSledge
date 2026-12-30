<script setup>
import DirectionModal from '~/components/shared/DirectionModal.vue'

const props = defineProps({ map: { type: Object, required: true } })
const directionsLink = computed(() => props.map.links.find(link => link.action === 'directions'))
const directions = ref(null)
</script>

<template>
  <section id="map" class="map" aria-labelledby="map-title">
    <div class="map__content">
      <h2 id="map-title" class="map__title">{{ map.title }}</h2>
      <p class="map__address">{{ map.venue }}<br />{{ map.address }}</p>
      <div class="map__links">
        <template v-for="link in map.links" :key="link.label">
          <button
            v-if="link.action === 'directions'"
            type="button"
            class="map__link"
            aria-haspopup="dialog"
            @click="directions.open()"
          >
            {{ link.label }}
          </button>
          <a
            v-else
            class="map__link"
            :href="link.href || undefined"
            target="_blank"
            rel="noopener noreferrer"
            :aria-disabled="!link.href"
          >
            {{ link.label }}
          </a>
        </template>
      </div>
      <ol class="map__legend">
        <li v-for="(place, index) in map.places" :key="place" class="map__place">
          <span class="map__number">{{ index + 1 }}</span>
          {{ place }}
        </li>
      </ol>
    </div>
    <div class="map__image">
      <Image :src="map.image" alt="Схема фестиваля с номерами площадок" width="876" height="712" />
    </div>
    <DirectionModal
      v-if="directionsLink"
      ref="directions"
      :title="directionsLink.label"
      :address="`${map.venue}, ${map.address}`"
      :sections="map.directions"
    />
  </section>
</template>

<style lang="scss">
.map {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 2.4rem;
  width: min(99.4rem, calc(100% - 4rem));
  margin-inline: auto;
  font: 600 1.6rem/1.1 $finlandica-text;

  @media (max-width: $tablet) {
    flex-direction: column;
    align-items: center;
    gap: 3.2rem;
  }
}

.map__content {
  width: min(100%, 53.2rem);
  flex-shrink: 0;
}

.map__title {
  margin: 0;
  font: 700 6rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-transform: uppercase;

  @media (max-width: $mobile) {
    font-size: 3.6rem;
  }
}

.map__address {
  margin: 1.3rem 0 2.4rem;
  line-height: 1.2;
}

.map__links {
  display: flex;
  flex-wrap: wrap;
  gap: 1.2rem;
}

.map__link {
  border: none;
  font: inherit;
  cursor: pointer;
  padding: 1rem 2.2rem;
  border-radius: 10rem;
  color: $blue-100;
  background: $white;
  text-decoration: none;

  &[aria-disabled='true'] {
    cursor: default;
  }

  @media (max-width: $mobile) {
    padding-inline: 1.4rem;
  }
}

.map__legend {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  grid-template-rows: repeat(8, auto);
  grid-auto-flow: column;
  gap: 0.4rem 1.6rem;
  margin: 6.6rem 0 0;
  padding: 0;
  list-style: none;

  @media (max-width: $mobile) {
    margin-top: 3.2rem;
    gap: 0.8rem;
  }
}

.map__place {
  display: flex;
  align-items: center;
  gap: 1.2rem;

  @media (max-width: $mobile) {
    gap: 0.6rem;
    font-size: min(1.4rem, 4vw);
  }
}

.map__number {
  display: flex;
  flex-shrink: 0;
  justify-content: center;
  align-items: center;
  width: 2.8rem;
  height: 2.8rem;
  border-radius: 50%;
  background: $section-background;
  color: $blue-200;
  font: 600 1.4rem/1 $jost;
  letter-spacing: -0.05rem;
}

.map__image {
  width: min(100%, 43.8rem);
  overflow: hidden;
  border-radius: 2rem;
}
</style>
