<template>
<div class="foo">
  <span class="foo__bar">
    test
  </span>
</div>
</template>

<style lang="scss" scoped>
  .foo {
    color: black;

    /deep/ &__bar {
      color: purple;
    }
  }
</style>

<script>
    export default {
    }
</script>
