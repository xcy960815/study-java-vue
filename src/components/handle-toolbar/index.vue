<template>
  <div class="handle-toolbar">
    <div class="handle-toolbar__left">
      <slot />
    </div>
    <div class="handle-toolbar__right">
      <el-tooltip :content="showSearch ? '隐藏搜索' : '显示搜索'" placement="top">
        <el-button class="handle-toolbar__btn" :icon="Search" @click="toggleSearch()" />
      </el-tooltip>
      <el-tooltip content="刷新" placement="top">
        <el-button class="handle-toolbar__btn" :icon="Refresh" @click="refresh()" />
      </el-tooltip>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { Search, Refresh } from '@element-plus/icons-vue'

defineOptions({
  name: 'handle-toolbar',
})
const showSearch = defineModel('showSearch', {
  default: true,
})
const emits = defineEmits(['queryTableData'])

const refresh = () => {
  emits('queryTableData')
}
const toggleSearch = () => {
  showSearch.value = !showSearch.value
}
</script>

<style lang="less" scoped>
.handle-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;

  &__left {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
  }

  &__right {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  &__btn {
    width: 32px;
    height: 32px;
    min-width: 32px;
    padding: 0;
    border-radius: 8px;
    color: var(--app-text-secondary);
    border-color: var(--app-border);
    background: transparent;

    &:hover {
      color: var(--app-text-primary);
      background-color: var(--app-bg-hover);
      border-color: var(--app-border);
    }
  }
}
</style>
