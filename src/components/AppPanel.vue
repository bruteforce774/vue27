<template>
  <section class="panel">
    <header v-if="$slots.header" class="panel-header">
      <slot name="header" />
    </header>

    <div class="panel-content">
      <slot />
    </div>

    <footer v-if="$slots.footer" class="panel-footer">
      <slot name="footer" />
    </footer>
  </section>
</template>

<style scoped>
.panel {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 16px;
}

.panel-header {
  border-bottom: 1px solid #ccc;
  padding-bottom: 12px;
  margin-bottom: 12px;
}

.panel-footer {
  border-top: 1px solid #ccc;
  padding-top: 12px;
  margin-top: 12px;
}
</style>
