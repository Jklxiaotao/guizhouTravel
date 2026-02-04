<template>
  <div class="map" id="map">
    <div class="map-content">
      <CEcharts :option="mapOption" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { getMapOption } from '@/modules/echartMap'
import CEcharts from '@/common/CEcharts.vue'
const mapOption = ref(getMapOption())
</script>

<style lang="css" scoped>
.map {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.map-content {
  position: absolute;
  width: 100%;
  height: 100%;
}
</style>
