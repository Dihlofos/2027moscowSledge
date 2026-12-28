<script setup>
defineProps({ program: { type: Object, required: true } })
</script>

<template>
  <section id="program" class="program" aria-labelledby="program-title">
    <Image class="program__background" src="/images/programm/bg.svg" />
    <div class="program__art" aria-hidden="true">
      <Image class="program__left-top" src="/images/programm/decor-left-top.svg" />
      <Image class="program__left-bottom" src="/images/programm/decor-left-bottom.svg" />
      <Image class="program__right" src="/images/decor.png" loading="eager" />
      <Image class="program__right-bottom" src="/images/programm/decor-right-bottom.svg" />
    </div>
    <div class="program__content">
      <h2 id="program-title" class="program__title">{{ program.title }}</h2>
      <div v-for="group in program.groups" :key="group.id" class="program__group" :class="'program__group--' + group.id">
        <div class="program__intro">
          <h3 class="program__heading">{{ group.title }}</h3>
          <p class="program__description">{{ group.description }}</p>
        </div>
        <div class="program__schedule">
          <ul v-for="row in group.rows" :key="row[0].time" class="program__row">
            <li v-for="item in row" :key="item.time" class="program__card" :class="{ 'program__card--photo': item.image }">
              <span class="program__time">{{ item.time }}</span>
              <p class="program__event">{{ item.title }}</p>
              <div v-if="item.image" class="program__photo">
                <Image :src="item.image" width="334" height="188" />
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style lang="scss">
.program {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  padding: 8.8rem 2rem 12.7rem;
  background: $blue-100;
  color: $white;

  @media (max-width: $tablet) {
    padding-block: 6rem 8rem;
  }
  @media (max-width: $mobile) {
    padding-block: 4.8rem 6rem;
  }
}

.program__art {
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
}

.program__background {
  position: absolute;
  inset: 0;
  z-index: -1;
  width: 100%;
  height: 100%;
  object-fit: cover;
  mix-blend-mode: multiply;
  opacity: 0.15;
}

.program__left-top {
  position: absolute;
  top: -1.4rem;
  left: -20.6rem;
  width: 41.2rem;
  max-width: none;

  @media (max-width: $desktop) {
    left: -33rem;
  }
  @media (max-width: $tablet) {
    left: -38rem;
  }
  @media (max-width: $mobile) {
    width: 22rem;
    left: -20rem;
  }
}

.program__left-bottom {
  position: absolute;
  bottom: -10.6rem;
  left: -35.5rem;
  width: 59.8rem;
  max-width: none;

  @media (max-width: $desktop) {
    left: -47rem;
  }
  @media (max-width: $mobile) {
    width: 30rem;
    left: -23rem;
    bottom: -9rem;
  }
}

.program__right {
  position: absolute;
  top: -69.8rem;
  left: calc(50% + 3.4rem);
  width: 218.6rem;
  max-width: none;
  transform: rotate(-9.99deg);

  @media (max-width: $desktop) {
    left: calc(50% + 16rem);
  }
  @media (max-width: $tablet) {
    top: -40rem;
    left: calc(50% + 6rem);
    width: 125rem;
  }
  @media (max-width: $mobile) {
    top: -21rem;
    left: calc(50% + 6rem);
    width: 62rem;
  }
}

.program__right-bottom {
  position: absolute;
  bottom: -21rem;
  left: calc(50% - 2.2rem);
  width: 91.6rem;
  max-width: none;

  @media (max-width: $tablet) {
    width: 72rem;
    bottom: -16rem;
  }
  @media (max-width: $mobile) {
    width: 42rem;
    bottom: -11rem;
    left: calc(50% - 8rem);
  }
}

.program__content {
  width: min(100%, 120.4rem);
  margin-inline: auto;

  @media (min-width: $wide) {
    transform: translateX(-0.2rem);
  }
}

.program__title {
  margin: 0 0 6.8rem;
  font: 700 6.8rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-transform: uppercase;
  text-align: center;

  @media (max-width: $mobile) {
    margin-bottom: 4rem;
    font-size: 3.6rem;
  }
}

.program__group {
  display: flex;
  flex-direction: column;
  gap: 4rem;

  & + & {
    margin-top: 11.1rem;
  }

  @media (max-width: $tablet) {
    gap: 3rem;
  }
  @media (max-width: $mobile) {
    gap: 2.4rem;

    & + & {
      margin-top: 6rem;
    }
  }
}

.program__intro {
  max-width: 31rem;
}

.program__heading {
  margin: 0 0 1.4rem;
  font: 700 4.8rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-transform: uppercase;

  @media (max-width: $mobile) {
    font-size: 3rem;
  }
}

.program__description {
  margin: 0;
  font: 600 1.6rem/1.1 $finlandica-text;
}

.program__group--slope .program__description {
  line-height: 1.2;
}

.program__group--stage .program__description {
  min-height: 3.6rem;
}

.program__schedule {
  display: flex;
  flex-direction: column;
  gap: 1.6rem;
}

.program__row {
  display: flex;
  gap: 1.6rem;
  margin: 0;
  padding: 0;
  list-style: none;

  @media (max-width: $tablet) {
    flex-direction: column;
  }
}

.program__card {
  position: relative;
  display: flex;
  flex: 1 1 0;
  flex-direction: column;
  justify-content: space-between;
  gap: 1.6rem;
  min-width: 0;
  min-height: 22rem;
  padding: 2.4rem;
  border-radius: 2.2rem;
  background: $section-background;

  @media (max-width: $tablet) {
    flex: none;
    min-height: 12rem;
  }
  @media (max-width: $mobile) {
    padding: 2rem;
    border-radius: 1.6rem;
  }
}

.program__group--slope .program__card {
  min-height: 14rem;
  background: $cream;

  @media (max-width: $tablet) {
    min-height: 12rem;
  }
}

.program__group--stage .program__row:first-child .program__card:first-child {
  @media (width > $tablet) {
    flex: 0 0 23rem;
  }
}

.program__group--stage .program__row:first-child .program__card:nth-child(2) {
  @media (width > $tablet) {
    flex: 0 0 25.9rem;
  }
}

.program__group--stage .program__row:nth-child(2) .program__card:first-child {
  @media (width > $tablet) {
    flex: 0 0 81rem;
  }
}

.program__group--stage .program__row:last-child .program__card:first-child,
.program__group--slope .program__row:last-child .program__card {
  @media (width > $tablet) {
    flex: 0 0 34.5rem;
  }
}

.program__group--slope .program__row:first-child .program__card:last-child {
  @media (width > $tablet) {
    flex: 0 0 74.2rem;
  }
}

.program__card--photo {
  padding-right: 37.4rem;
  min-height: 22rem;

  @media (max-width: $mobile) {
    padding: 2rem;
  }
}

.program__time {
  color: $red-100;
  font: 700 1.8rem/1.1 $finlandica-text;
}

.program__event {
  margin: 0;
  color: $blue-200;
  font: 600 2.8rem/1.05 $xmind;
  white-space: pre-line;

  @media (max-width: $mobile) {
    font-size: 2.2rem;
  }
}

.program__photo {
  position: absolute;
  top: 1.6rem;
  right: 1.6rem;
  width: 33.4rem;
  overflow: hidden;
  border-radius: 2rem;

  @media (max-width: $mobile) {
    position: static;
    width: 100%;
    border-radius: 1.2rem;
  }
}
</style>
