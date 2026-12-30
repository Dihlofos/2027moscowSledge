<script setup lang="ts">
import Image from '~/components/ui/Image.vue'

defineProps<{
  title: string
  address: string
  sections: { icon: string; title: string; text: string }[]
}>()

const dialog = ref<HTMLDialogElement>()

function open() {
  dialog.value?.showModal()
}

function onBackdropClick(event: MouseEvent) {
  const bounds = dialog.value!.getBoundingClientRect()
  if (event.clientX < bounds.left || event.clientX > bounds.right ||
      event.clientY < bounds.top || event.clientY > bounds.bottom) {
    dialog.value?.close()
  }
}

defineExpose({ open })
</script>

<template>
  <dialog ref="dialog" class="modal" aria-labelledby="modal-title" @click.self="onBackdropClick">
    <button class="modal__close" type="button" aria-label="Закрыть" @click="dialog?.close()">
      <svg xmlns="http://www.w3.org/2000/svg" width="31" height="31" viewBox="0 0 31 31" fill="none">
        <path d="M1.41406 1.41418L29.4141 29.4142M29.4141 1.41418L1.41406 29.4142" stroke="currentColor" stroke-width="4"/>
      </svg>
    </button>

    <h2 id="modal-title" class="modal__title">{{ title }}</h2>
    <div class="modal__content">
      <p class="modal__address">{{ address }}</p>
      <div v-for="section in sections" :key="section.title" class="modal__section">
        <Image
          :src="`/images/icons/${section.icon}.svg`"
          alt=""
          width="24"
          height="24"
          class="modal__section-icon"
        />
        <div class="modal__section-body">
          <h3 class="modal__section-title">{{ section.title }}</h3>
          <p class="modal__section-text">{{ section.text }}</p>
        </div>
      </div>
    </div>
  </dialog>
</template>

<style lang="scss" scoped>
:global(html:has(.modal[open])) {
  overflow: hidden;
}

.modal {
  border: none;
  margin: auto;
  width: calc(100% - 4rem);

  &::backdrop {
    background: rgba($black, 0.5);
  }

  background-color: $blue-200;
  border-radius: 1.3rem;
  max-width: 76rem;
  padding: 4.2rem 5rem 4rem;
  max-height: 90dvh;
  overflow-y: auto;

  @media (max-width: $mobile) {
    padding: 3rem 2rem 2.5rem;
  }

  &__close {
    position: absolute;
    top: 2rem;
    right: 2rem;
    border: none;
    background: none;
    color: $ice;
    cursor: pointer;
    padding: 0;
    line-height: 0;
    width: 3.1rem;
    height: 3.1rem;

    &:hover {
      opacity: 0.7;
    }

    @media (max-width: $mobile) {
      top: 1.5rem;
      right: 1.5rem;

      width: 2.4rem;
      height: 2.4rem;
    }
  }

  &__close svg {
    width: 100%;
    height: 100%;
  }

  &__title {
    font-family: $xmind;
    font-size: 4.2rem;
    font-weight: 700;
    line-height: 1;
    color: $white;
    text-transform: uppercase;
    margin: 0 0 3.2rem;
    padding-right: 3rem;

    @media (max-width: $tablet) {
      font-size: 3.2rem;
      margin: 0 0 2.5rem;
    }

    @media (max-width: $mobile) {
      font-size: 2.4rem;
      margin: 0 0 2rem;
    }
  }

  &__content {
    display: flex;
    flex-direction: column;
    gap: 2.6rem;
  }

  &__address {
    font-family: $finlandica-text;
    font-size: 1.4rem;
    font-weight: 400;
    line-height: 1.3;
    color: $white;
    margin: 0 0 0.5rem;
  }

  &__section {
    display: flex;
    align-items: flex-start;
    gap: 1.3rem;
  }

  &__section-icon {
    filter: brightness(0) invert(1);
    flex-shrink: 0;
    display: block;
    margin-top: 0.2rem;
  }

  &__section-body {
    display: flex;
    flex-direction: column;
    gap: 0.8rem;
  }

  &__section-title {
    font-family: $finlandica-text;
    font-size: 1.8rem;
    font-weight: 700;
    line-height: 1.3;
    color: $ice;
    text-transform: uppercase;
    margin: 0;

    @media (max-width: $mobile) {
      font-size: 1.6rem;
    }
  }

  &__section-text {
    white-space: pre-line;
    font: 400 1.6rem/1.4 $finlandica-text;
    color: $white;
    margin: 0;
  }
}

</style>