<template>
  <el-container class="layout-container w-screen h-screen flex">
    <layout-menu></layout-menu>
    <el-container class="layout-view-container flex-1 flex flex-col">
      <layout-header></layout-header>
      <el-main class="layout-main-container flex-1">
        <!-- https://element-plus.org/zh-CN/guide/i18n.html -->
        <el-config-provider :locale="locale">
          <router-view v-if="!props.content" v-slot="{ Component }">
            <transition name="fade-transform" mode="out-in">
              <keep-alive :include="keepLiveList">
                <component :is="Component" :key="route.fullPath" />
              </keep-alive>
            </transition>
          </router-view>
          <component v-else :is="props.content"></component>
        </el-config-provider>
      </el-main>
    </el-container>
  </el-container>
</template>

<script lang="ts" setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useSystemInfoStore } from '@store'
import LayoutHeader from './header/index.vue'
import LayoutMenu from './menu/index.vue'
import { useOrderNotifications } from '@/composables/useOrderNotifications'
// import zhCn from 'element-plus/lib/locale/lang/zh-cn'
// @ts-ignore
import locale from 'element-plus/dist/locale/zh-cn.mjs'
// let  locale=zhCn
const route = useRoute()
const systemInfoStore = useSystemInfoStore()
const keepLiveList = computed(() => systemInfoStore.getKeepLiveList)
useOrderNotifications()

const props = defineProps({
  content: {
    type: Object,
    default: null,
  },
})
</script>

<style lang="less" scoped>
.layout-container {
  position: relative;
  background-color: var(--el-bg-color);
  color: var(--el-text-color-primary);
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.05);

  .layout-view-container {
    flex-direction: column;
    background-color: var(--el-bg-color-page);
    transition: all 0.3s ease;
    position: relative;
    overflow: hidden;

    .layout-main-container {
      background-color: var(--app-bg-canvas);
      padding: 20px 24px;
      overflow-y: auto;
      transition: all 0.3s ease;
      position: relative;
      z-index: 1;
    }
  }
}
</style>
