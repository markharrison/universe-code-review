<template>
  <div class="slidev-layout deck-standard">
    <SlideBranding />
    <slot name="artwork" />
    <header class="deck-title">
      <slot name="title" />
    </header>
    <main class="deck-content">
      <slot />
    </main>
    <SlideFooter>
      <slot name="footer-left" />
    </SlideFooter>
  </div>
</template>
