<script setup>
defineProps({ groups: { type: Array, required: true } })
</script>

<template>
  <section class="special">
    <Image class="special__left" src="/images/spec/decor-left.png" loading="eager" />
    <Image class="special__right" src="/images/spec/decor-right.png" loading="eager" />
    <div v-for="group in groups" :key="group.id" :id="group.id" class="special__group">
      <div class="special__intro">
        <div>
          <h2 class="special__heading">{{ group.title }}</h2>
          <p class="special__location">
            <Image class="special__pin" src="/images/pin.svg" width="24" height="24" />
            {{ group.location }}
          </p>
        </div>
        <p class="special__description">{{ group.description }}</p>
      </div>
      <ul class="special__cards" :class="{ 'special__cards--pairs': group.id === 'Mash' }">
        <li v-for="activity in group.activities" :key="activity.title"
          class="special__card" :class="{ 'special__card--cream': activity.cream }">
          <h3 class="special__name">{{ activity.title }}</h3>
          <p class="special__details">{{ activity.description }}</p>
        </li>
      </ul>
    </div>
  </section>
</template>

<style lang="scss">
.special {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  padding: 8.8rem 2rem 12rem;
  background: $red-100;
  color: $white;

  @media (max-width: $tablet) {
    padding-block: 6rem 8rem;
  }
  @media (max-width: $mobile) {
    padding-block: 4.8rem 6rem;
  }
}

.special__left {
  position: absolute;
  z-index: -1;
  top: -7.9rem;
  right: calc(50% + 65rem);
  width: 62.1rem;
  max-width: none;

  @media (max-width: $mobile) {

    display: none;
  }
}

.special__right {
  position: absolute;
  z-index: -1;
  bottom: -52.9rem;
  left: calc(50% + 45.8rem);
  width: 120.4rem;
  max-width: none;

  @media (max-width: $mobile) {
    bottom: -27rem;
    left: 31%;
    width: 60rem;
  }
}

.special__group {
  max-width: 99.6rem;
  margin-inline: auto;

  & + & {
    margin-top: 12rem;
  }
  @media (max-width: $mobile) {
    & + & {
      margin-top: 6rem;
    }
  }
}

.special__intro {
  display: flex;
  justify-content: space-between;
  gap: 2rem;
  margin-bottom: 6.8rem;

  @media (max-width: $mobile) {
    flex-direction: column;
    margin-bottom: 3.2rem;
  }
}

.special__heading {
  margin: 0 0 0.6rem;
  font: 700 4rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-transform: uppercase;
  white-space: pre-line;

  @media (max-width: $mobile) {
    font-size: 3rem;
  }
}

.special__location {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin: 0;
  color: $cream;
  font: 700 2rem/1.1 $finlandica-text;
}

.special__pin {
  filter: brightness(1.08) sepia(0.35);
}

.special__description {
  max-width: 40.8rem;
  margin: 0.3rem 0 0;
  font: 600 2rem/1.1 $finlandica-text;
  white-space: pre-line;
}

.special__cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1.6rem;
  margin: 0;
  padding: 0;
  list-style: none;

  @media (max-width: $mobile) {
    flex-direction: column;
  }
}

.special__card {
  display: flex;
  flex: 1;
  flex-direction: column;
  justify-content: space-between;
  gap: 2rem;
  min-height: 24.6rem;
  padding: 2rem;
  border-radius: 2rem;
  background: $white;
  color: $ink;

  &--cream {
    background: $cream;
  }
  @media (max-width: $mobile) {
    min-height: auto;
  }
}

.special__cards--pairs .special__card {
  flex-basis: calc(50% - 0.8rem);
  min-height: 18rem;
  padding-right: 4rem;

  @media (max-width: $mobile) {
    min-height: auto;
    padding-right: 2rem;
  }
}

.special__name {
  margin: 0;
  color: $red-200;
  font: 700 2.6rem/1.1 $xmind;
  letter-spacing: -0.015em;
  white-space: pre-line;
}

.special__details {
  margin: 0;
  font: 500 2rem/1.19 $finlandica-text;
  white-space: pre-line;
}
</style>
