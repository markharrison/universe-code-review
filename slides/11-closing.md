---
title: Contact
layout: content
---

<script setup lang="ts">
import GitHubWordmark from '~icons/logos/github'
</script>

<div class="closing-logo" role="img" aria-label="GitHub">
  <StackIcon name="github" />
  <GitHubWordmark class="stack-icon closing-wordmark" aria-hidden="true" />
</div>

<style scoped>
.closing-logo {
  position: absolute;
  top: 244px;
  left: 47.8%;
  display: flex;
  align-items: center;
  gap: 22px;
  transform: translateX(-50%);
}

.closing-logo :deep(.stack-icon) {
  width: 80px;
  height: 80px;
  flex: none;
}

.closing-logo .closing-wordmark {
  width: 274px;
  height: auto;
}
</style>
