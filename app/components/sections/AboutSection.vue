<script setup>
defineProps({ about: { type: Object, required: true } })
</script>

<template>
  <section id="about" class="about" aria-labelledby="about-title">
    <div class="about__intro">
      <h2 id="about-title" class="about__title">{{ about.title }}</h2>
      <p v-for="paragraph in about.paragraphs" :key="paragraph" class="about__paragraph">
        {{ paragraph }}
      </p>
    </div>
    <ul class="about__cards">
      <li v-for="card in about.cards" :key="card.title" class="about__card">
        <Image class="about__decor" :src="card.decor" alt="" />
        <h3 class="about__card-title">{{ card.title }}</h3>
        <p class="about__description">{{ card.description }}</p>
      </li>
    </ul>
  </section>
</template>

<style lang="scss">
.about {
  width: min(99.6rem, calc(100% - 4rem));
  margin-inline: auto;
  padding-top: 8.8rem;

  @media (max-width: $tablet) {
    padding-top: 6rem;
  }

  @media (max-width: $mobile) {
    padding-top: 4.8rem;
  }
}

.about__intro {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
  max-width: 60.4rem;
  margin-inline: auto;
  text-align: center;
}

.about__title {
  margin: 0 0 1.4rem;
  font: 700 6.8rem/1.1 $xmind;
  letter-spacing: -0.005em;
  text-transform: uppercase;

  @media (max-width: $mobile) {
    font-size: min(4rem, 9vw);
    margin-bottom: 0.8rem;
  }
}

.about__paragraph {
  margin: 0;
  font: 500 2rem/1.2 $finlandica-text;

  @media (max-width: $mobile) {
    font-size: 1.8rem;
    text-wrap: balance;
  }
}

.about__cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.6rem;
  margin: 6.4rem 0 0;
  padding: 0;
  list-style: none;

  @media (max-width: $mobile) {
    grid-template-columns: 1fr;
    margin-top: 3.2rem;
  }
}

.about__card {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 1rem;
  min-height: 18rem;
  padding: 2rem 10rem 2rem 2rem;
  overflow: hidden;
  border-radius: 2rem;
  background: $white;
  color: $ink;

  &:first-child,
  &:last-child {
    background: $cream;
  }

  @media (max-width: $tablet) {
    padding-right: 8rem;
  }

  @media (max-width: $mobile) {
    padding: 1.6rem 6.4rem 1.6rem 1.6rem;
    min-height: 0;
  }
}

.about__decor {
  position: absolute;
  top: 0;
  right: 0;
  pointer-events: none;

  @media (max-width: $tablet) {
    width: 8rem;
  }
  @media (max-width: $mobile) {
    width: 6.4rem;
  }
}

.about__card-title {
  position: relative;
  margin: 0;
  font: 600 2.6rem/1.1 $xmind;
  color: $red-200;

  @media (max-width: $mobile) {
    font-size: 2.1rem;
  }
}

.about__description {
  position: relative;
  margin: 0;
  font: 500 2rem/1.19 $finlandica-text;

  @media (max-width: $mobile) {
    font-size: 1.7rem;
  }
}
</style>
