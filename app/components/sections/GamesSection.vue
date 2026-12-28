<script setup>
defineProps({ games: { type: Object, required: true } })
</script>

<template>
  <section id="games" class="games" aria-labelledby="games-title">
    <Image class="games__background" src="/images/games/bg.svg" loading="eager" />
    <Image class="games__left" src="/images/decor.png" loading="eager" />
    <Image class="games__right" src="/images/decor.png" loading="eager" />
    <div class="games__content">
      <div class="games__intro">
        <div>
          <h2 id="games-title" class="games__heading">{{ games.title }}</h2>
          <p class="games__location">
            <Image class="games__pin" src="/images/pin.svg" width="24" height="24" />
            {{ games.location }}
          </p>
        </div>
        <p class="games__description">{{ games.description }}</p>
      </div>
      <ul v-for="row in games.rows" :key="row[0]" class="games__row">
        <li v-for="name in row" :key="name" class="games__item">{{ name }}</li>
      </ul>
      <div class="games__intro games__intro--rest">
        <div>
          <h2 class="games__heading">{{ games.rest.title }}</h2>
          <p class="games__location">
            <Image class="games__pin" src="/images/pin.svg" width="24" height="24" />
            {{ games.location }}
          </p>
        </div>
        <p class="games__description">{{ games.rest.description }}</p>
      </div>
      <ul class="games__cards">
        <li v-for="card in games.rest.cards" :key="card.title" class="games__card">
          <Image class="games__decor" :src="card.decor" />
          <h3 class="games__name">{{ card.title }}</h3>
          <p class="games__details">{{ card.description }}</p>
        </li>
      </ul>
    </div>
  </section>
</template>

<style lang="scss">
.games {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  padding: 8.8rem 2rem 14rem;
  background: $blue-100;
  color: $white;

  @media (max-width: $tablet) {
    padding-block: 6rem 8rem;
  }
  @media (max-width: $mobile) {
    padding-block: 4.8rem 6rem;
  }
}

.games__background {
  position: absolute;
  z-index: -1;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top;
  mix-blend-mode: multiply;
}

.games__left {
  position: absolute;
  z-index: -1;
  right: calc(50% + 30.9rem);
  top: -28.4rem;
  width: 171.1rem;
  max-width: none;

  @media (max-width: $mobile) {
    right: 75%;
    width: 80rem;
    top: -12rem;
  }
}

.games__right {
  position: absolute;
  z-index: -1;
  left: calc(50% + 26.6rem);
  top: -41.1rem;
  width: 209rem;
  max-width: none;
  transform: rotate(-9.99deg);

  @media (max-width: $mobile) {
    left: 75%;
    width: 90rem;
    top: 42rem;
  }
}

.games__content {
  max-width: 99.6rem;
  margin-inline: auto;
}

.games__intro {
  display: flex;
  justify-content: space-between;
  gap: 2rem;
  margin-bottom: 6.8rem;

  &--rest {
    margin-top: 12rem;
  }
  @media (max-width: $mobile) {
    flex-direction: column;
    margin-bottom: 3.2rem;

    &--rest {
      margin-top: 6rem;
    }
  }
}

.games__heading {
  margin: 0 0 0.6rem;
  font: 700 4rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-transform: uppercase;

  @media (max-width: $mobile) {
    font-size: 3rem;
  }
}

.games__location {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin: 0;
  color: $cream;
  font: 700 2rem/1.1 $finlandica-text;
}

.games__pin {
  filter: brightness(1.08) sepia(0.35);
}

.games__description {
  max-width: 40.8rem;
  margin: 0.3rem 0 0;
  font: 600 2rem/1.1 $finlandica-text;
}

.games__row {
  display: flex;
  gap: 1.6rem;
  margin: 0;
  padding: 0;
  list-style: none;

  & + & {
    margin-top: 1.6rem;
  }
  @media (max-width: $mobile) {
    flex-direction: column;
  }
}

.games__item {
  flex: 1;
  padding: 2rem;
  border-radius: 1.2rem;
  background: $white;
  color: $blue-100;
  font: 700 2.4rem/1.1 $xmind;
  letter-spacing: -0.015em;
  text-align: center;

  @media (min-width: $laptop) {
    .games__row:first-of-type &:nth-child(2) {
      flex: 0 0 18.8rem;
    }
    .games__row + .games__row &:last-child {
      flex: 0 0 30.2rem;
      padding-inline: 1rem;
    }
  }
}

.games__cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1.6rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.games__card {
  position: relative;
  display: flex;
  flex: 1 0 calc(50% - 0.8rem);
  flex-direction: column;
  justify-content: space-between;
  gap: 2rem;
  min-height: 14rem;
  padding: 2rem 4rem 2rem 2rem;
  overflow: hidden;
  border-radius: 2rem;
  background: $white;
  color: $ink;

  @media (max-width: $mobile) {
    flex-basis: 100%;
    padding-right: 2rem;
  }
}

.games__decor {
  position: absolute;
  top: 0;
  right: 0;
  width: 10.6rem;

  @media (max-width: $mobile) {
    width: 6rem;
  }
}

.games__name {
  margin: 0;
  padding-right: 7rem;
  color: $blue-100;
  font: 700 2.6rem/1.1 $xmind;
  letter-spacing: -0.015em;
}

.games__details {
  margin: 0;
  font: 500 2rem/1.19 $finlandica-text;
  white-space: pre-line;
}
</style>
