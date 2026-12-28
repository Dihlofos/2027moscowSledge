<script setup>
import { computed } from 'vue'
import HeroSection from '~/components/sections/HeroSection.vue'
import FestivalInfo from '~/components/shared/FestivalInfo.vue'
import ProgramSection from '~/components/sections/ProgramSection.vue'
import ZonesSection from '~/components/sections/ZonesSection.vue'
import SpecialProgramSection from '~/components/sections/SpecialProgramSection.vue'
import GamesSection from '~/components/sections/GamesSection.vue'
import { useLocaleData } from '~/composables/useLocale'

const localeData = useLocaleData()
const pageData = computed(() => localeData.value.pages.index)
</script>
<template>
  <main>
    <HeroSection :hero="pageData.hero" />
    <FestivalInfo :about="pageData.about" :map="pageData.map" />
    <ProgramSection :program="pageData.program" />
    <ZonesSection :zones="pageData.zones" />
    <SpecialProgramSection :groups="pageData.specialProgram" />
    <GamesSection :games="pageData.games" />
    <PartnersSection v-bind="pageData.partners" :organizers="pageData.hero.logos" />
    <FaqSection v-bind="pageData.faq" />
  </main>
</template>
