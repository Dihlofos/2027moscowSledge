<script setup>
defineProps({
  items: { type: Array, required: true },
  tiled: { type: Boolean, default: false },
  mobileCompact: { type: Boolean, default: false },
})
</script>

<template>
  <ul class="logos" :class="{ 'logos--tiled': tiled, 'logos--mobile-compact': mobileCompact }">
    <li v-for="item in items" :key="item.src" class="logos__item">
      <a class="logos__link" :href="item.href" target="_blank" rel="noopener noreferrer">
        <Image
          class="logos__image"
          :src="tiled && item.tiledSrc ? item.tiledSrc : item.src"
          :alt="item.alt"
          :width="item.width"
          :height="item.height"
          :loading="tiled ? 'lazy' : 'eager'"
        />
      </a>
    </li>
  </ul>
</template>

<style lang="scss">
.logos {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1.2rem;
  width: min(100%, 48.6rem);
  list-style: none;
  margin: 0;
  padding: 0;
  opacity: 0.9;
}
.logos__image {
  object-fit: contain;
}

.logos--mobile-compact {
  width: min(100%, 58.8rem);
  opacity: 1;
  @media (max-width: $mobile) {
    align-items: flex-start;
    flex-wrap: nowrap;
    gap: 0.6rem;
    min-height: 3rem;
  }
}

.logos--mobile-compact .logos__image {
  @media (max-width: $mobile) {
    width: auto;
    height: min(2.4rem, 6.4vw);
  }
}

.logos--tiled {
  align-items: stretch;
  flex-wrap: nowrap;
  gap: 1.6rem;
  width: min(100%, 99.6rem);
  margin-inline: auto;
  opacity: 1;

  @media (max-width: $mobile) {
    flex-wrap: wrap;
  }
}

.logos--tiled .logos__item {
  display: flex;
  flex: 1 1 0;
  min-width: 0;
  border-radius: 1.2rem;
  background: $white;

  @media (max-width: $mobile) {
    flex-basis: calc((100% - 1.6rem) / 2);
  }
}

.logos--tiled .logos__link {
  display: flex;
  flex: 1;
  align-items: center;
  justify-content: center;
  min-width: 0;
  min-height: 13rem;
  padding: 2.4rem 3.6rem;
  border-radius: inherit;

  @media (max-width: $tablet) {
    padding-inline: 2rem;
  }

  @media (max-width: $mobile) {
    min-height: 9.6rem;
    padding: 1.6rem;
  }

  &:focus-visible {
    outline: 0.2rem solid $blue-200;
    outline-offset: -0.4rem;
  }
}

.logos--tiled .logos__image {
  display: block;
  width: auto;
  max-width: 100%;
  height: 6rem;

  @media (max-width: $mobile) {
    max-height: 4.5rem;
  }
}

.logos--tiled .logos__item:nth-child(even) .logos__image {
  height: 5rem;
}
</style>
