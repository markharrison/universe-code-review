<template>
  <footer class="deck-footer">
    <StackIcon name="github" />
    <slot />
    <span class="deck-footer-event">Universe on the Road</span>
    <span class="deck-footer-email">mark.harrison@microsoft.com</span>
  </footer>
</template>

<style scoped>
.deck-footer {
  position: absolute;
  z-index: 10;
  inset: auto 0 0;
  box-sizing: border-box;
  height: var(--deck-footer-height);
  display: flex;
  align-items: center;
  gap: 18px;
  padding: 0 24px 0 12px;
  border-top: 3px solid #08872a;
  background: var(--deck-background);
  color: var(--deck-email-color);
  font: 14px/1.2 "Segoe UI", Arial, sans-serif;
  white-space: nowrap;
  pointer-events: none;
}

.deck-footer > .stack-icon {
  width: 32px;
  height: 32px;
  flex-basis: 32px;
}

.deck-footer-event {
  margin-left: auto;
  text-transform: uppercase;
  /* Align capital-letter ink with the email's ascenders and descenders. */
  transform: translateY(0.5px);
}

.deck-footer :slotted(a) {
  pointer-events: auto;
}
</style>
