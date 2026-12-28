<script setup>
import EventBanner from '~/components/shared/EventBanner.vue'

defineProps({ dummy: { type: Object, required: true } })
</script>

<template>
  <EventBanner :event="dummy">
    <p class="dummy__announcement">{{ dummy.announcement }} {{ dummy.announcementEnd }}</p>
    <p class="dummy__portal">
      {{ dummy.portal.prefix }}
      <a :href="dummy.portal.href" target="_blank" rel="noopener noreferrer">{{ dummy.portal.label }}</a>
    </p>
  </EventBanner>
</template>

<style lang="scss">
.dummy__announcement {
  width: min(100%, 53.1rem);
  margin: 1.5rem 0 0;
  font: 500 2rem/1.2 $finlandica-text;

  @media (max-width: $mobile) {
    margin-top: 3.4rem;
    font-size: 1.8rem;
    text-align: left;
  }
}

.dummy__portal {
  width: min(100%, 51rem);
  margin: 1.5rem 0 0;
  padding: 2rem 2.4rem;
  border-radius: 1.2rem;
  background: $section-background;
  color: $blue-200;
  font: 500 1.8rem/1.2 $finlandica-text;

  @media (max-width: $mobile) {
    margin-top: 2rem;
    padding: 1.8rem 2rem;
    font-size: 1.6rem;
    text-align: left;
  }

  a {
    color: $blue-100;
    font-weight: 600;
    text-underline-position: from-font;
  }
}
</style>
