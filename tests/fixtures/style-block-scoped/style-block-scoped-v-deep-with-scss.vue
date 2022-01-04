<template>
<div>
  <div class="foo">
    foo
  </div>
</div>
</template>

<style lang="scss" scoped>
  .foo {
    color: red;
    &::v-deep .bar {
      color: blue;
    }
  }
</style>

<script>
    export default {
    }
</script>
