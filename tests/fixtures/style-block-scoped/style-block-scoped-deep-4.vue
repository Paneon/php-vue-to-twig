<template>
<div class="foo">
  <ul>
    <li id="first">foo</li>
    <li>foo</li>
  </ul>
  <a href="#" target="_blank">foo</a>
</div>
</template>

<style scoped>
  .foo::v-deep ul > li {
   color: purple;
  }
  .foo::v-deep ul #first {
    color: red;
  }
  .foo::v-deep [target=_blank] {
    color: blue;
  }
</style>

<script>
    export default {
    }
</script>
