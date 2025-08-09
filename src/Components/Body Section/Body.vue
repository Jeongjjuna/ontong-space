<script setup lang="ts">

import Top from "@/Components/Body Section/Top Section/Top.vue";
import Listing from "@/Components/Body Section/Listing Section/Listing.vue";
import Activity from "@/Components/Body Section/Activity  Section/Activity.vue";
</script>

<template>
  <div class="mainContent">
    <Top/>
    <div class="bottom flex">
      <Listing/>
      <Activity/>
    </div>
  </div>
</template>

<style scoped lang="scss">
.mainContent {
  width: 88%;
  height: 100%;
  padding: 2rem;
  overflow: auto;

  .bottom {
    margin-top: 2rem;
    gap: 2rem;
    align-items: flex-start;
  }
}

@media screen and (max-width: 1300px) {
  .mainContent {
    .bottom {
      flex-direction: column;
    }
  }
}
</style>