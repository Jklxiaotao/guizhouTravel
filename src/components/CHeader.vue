<template>
  <div class="header-box">
    <header>贵州省旅游指标监控平台</header>
  </div>
</template>

<script setup lang="ts"></script>

<style lang="css" scoped>
.header-box {
  position: absolute;
  z-index: 1000;
  margin: 0 12px;
  top: 12px;
  left: 0;
  width: 100%;
  width: calc(100% - 24px);
  height: 87px;
  background: url('@/assets/images/顶部标题.png') no-repeat center center;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  font-weight: 800;
  letter-spacing: 12px;
  color: rgba(230, 239, 253);
}
</style>
