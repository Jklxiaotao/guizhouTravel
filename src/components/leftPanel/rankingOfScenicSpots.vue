<template>
  <CPanel>
    <template #header>景点人流排名</template>
    <template #content>
      <vue3ScrollSeamless
        :dataList="list"
        class="list"
        :class-option="{
          limitMoveNum: 1,
        }"
      >
        <div class="list-warpper">
          <article class="list__item" v-for="(item, index) in list" :key="index">
            <section class="item__index">{{ 'NO.' + (index + 1) }}</section>
            <section class="item__label">{{ item.label }}</section>
            <!-- 进度条 -->
            <div class="progress">
              <span
                class="progress__conent"
                :style="{
                  left: getProgressValue(item.value),
                }"
              ></span>
            </div>
          </article>
        </div>
      </vue3ScrollSeamless>
    </template>
  </CPanel>
</template>
<script lang="ts" setup>
import { vue3ScrollSeamless } from 'vue3-scroll-seamless'
import CPanel from '@/common/CPanel.vue'
import { onMounted, ref } from 'vue'
import { rankingOfScenicSpots } from '@/assets/data/人流排名'
// 2. 配置滚动参数（核心：设置 time 相关的 speed 和 waitTime）
const scrollOptions = ref<any>({
  // 滚动速度：设置为 0.5（比默认 1 慢，滚动更平缓）
  speed: 0.5,
  // 步进式滚动停留时间：设置为 2000 毫秒（2秒），仅步进式生效
  waitTime: 2000,
  // 可选：设置滚动方向（0 向下，1 向上，2 向左，3 向右），默认 1 向上
  direction: 1,
  // 可选：是否开启步进式滚动（默认 false 连续滚动，true 步进式滚动）
  isStep: false,
  // 可选：步进式滚动时，每一步滚动的距离（默认 50 px）
  stepLength: 1,
})
const list = ref<{ label: string; value: number }[]>([])
let maxValue = 0
const getProgressValue = (value: number) => {
  return -((maxValue - value) / maxValue) * 100 + '%'
}
onMounted(() => {
  list.value = rankingOfScenicSpots.sort((a, b) => {
    return b.value - a.value
  })
  maxValue = rankingOfScenicSpots.reduce((acc, item) => acc + item.value, 0)
})
</script>
<style lang="scss" scoped>
.list {
  // max-height: 200px;
  height: 200px;
  outline: none;
  overflow: hidden;
  &__item {
    position: relative;
    width: 100%;
    height: 40px;
    display: flex;
    align-items: center;
    gap: 28px;
    padding: 0 12px 0 24px;
    box-sizing: border-box;
    font-size: 14px;
    &:nth-of-type(even) {
      background: linear-gradient(90deg, rgba(92, 109, 152, 0.8), rgba(92, 109, 152, 0));
    }
    .item__index {
      width: 30px;
      color: rgba(244, 168, 65, 1);
    }
    .item__label {
      width: 100px;
      height: 100%;
      line-height: 40px;
      overflow: hidden;
      color: rgba(201, 211, 234, 1);
    }
    .progress {
      position: relative;
      width: 156px;
      height: 5px;
      background: rgba(100, 110, 132, 1);
      overflow: hidden;
      .progress__conent {
        position: absolute;
        left: -100%;
        height: 100%;
        width: 100%;
        background: linear-gradient(90deg, #ffa832, #f8c47d);
      }
    }
  }
}
.warp {
  height: 270px;
  width: 360px;
  margin: 0 auto;
  overflow: hidden;
}
</style>
