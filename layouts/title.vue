<script setup lang="ts">
import SlideFrame from './SlideFrame.vue'
</script>

<template>
  <SlideFrame class="deck-title-slide">
    <template #artwork>
      <div class="title-banner">
        <slot name="banner" />
      </div>
    </template>
    <template #title>
      <slot name="title" />
    </template>
    <slot />
  </SlideFrame>
</template>

<style scoped>
.deck-title-slide {
  --title-banner-top: 4px;
  --title-banner-height: calc(810px - var(--title-banner-top) - var(--deck-footer-height));
  --title-banner-width: calc(var(--title-banner-height) * 197 / 856);
  --deck-title-top: 50px;
  --deck-content-top: calc(660px - var(--deck-footer-height));

  overflow: hidden;
}

.title-banner {
  position: absolute;
  inset: var(--title-banner-top) auto var(--deck-footer-height) 0;
  width: var(--title-banner-width);
}

.title-banner :deep(img) {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
  object-position: left center;
}

.deck-title-slide :deep(.deck-title) {
  left: calc(var(--title-banner-width) + 32px);
}

.deck-title-slide :deep(.title-event) {
  margin: 0;
  color: var(--deck-accent);
  font: 20px/1.2 Consolas, "Liberation Mono", monospace;
  text-transform: uppercase;
}

.deck-title-slide :deep(.deck-title h1) {
  margin-top: 44px;
  color: #fff;
  font-size: 96px;
  font-weight: 400;
  line-height: 1.08;
  letter-spacing: -3px;
}

.deck-title-slide :deep(.deck-content) {
  right: 0;
  bottom: var(--deck-footer-height);
  left: var(--title-banner-width);
  display: flex;
  align-items: center;
  gap: 18px;
  box-sizing: border-box;
  padding: 0 16px;
}

.deck-title-slide :deep(.title-avatar) {
  width: 116px;
  height: 116px;
  object-fit: contain;
}

.deck-title-slide :deep(.title-presenter) {
  margin: 0;
  font-size: 20px;
  line-height: 1.5;
}

.deck-title-slide :deep(.title-presenter strong) {
  color: #fff;
  font-size: 1.15em;
}
</style>
