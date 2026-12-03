<template>
  <div class="theme-switch-container">
    <el-tooltip :content="fullscreen ? '退出全屏' : '全屏'" placement="bottom">
      <el-button
        class="theme-btn"
        :icon="FullScreen"
        :aria-label="fullscreen ? '退出全屏' : '全屏'"
        @click="toggleFullscreen()"
      />
    </el-tooltip>
    <el-tooltip :content="isDark ? '切换到亮色' : '切换到暗色'" placement="bottom">
      <el-button
        class="theme-btn"
        :icon="isDark ? Sunny : Moon"
        :aria-label="isDark ? '切换到亮色' : '切换到暗色'"
        @click="setMode(isDark ? 'light' : 'dark')"
      />
    </el-tooltip>
    <el-tooltip content="个性化设置" placement="bottom">
      <el-button
        class="theme-btn"
        :icon="Brush"
        aria-label="个性化设置"
        @click="drawerVisible = true"
      />
    </el-tooltip>
  </div>
</template>

<script lang="ts" setup>
import { useFullscreen } from '@/composables/useFullscreen'
import { useSystemTheme } from '@/utils/system-style'
import { Brush, FullScreen, Moon, Sunny } from '@element-plus/icons-vue'

const { fullscreen, toggleFullscreen } = useFullscreen()
const { isDark, setMode, drawerVisible } = useSystemTheme()
</script>

<style lang="less" scoped>
.theme-switch-container {
  display: flex;
  align-items: center;
  gap: 6px;

  .theme-btn {
    width: 32px;
    height: 32px;
    min-width: 32px;
    padding: 0;
    border: none;
    border-radius: 8px;
    background: transparent;
    color: var(--app-text-secondary);
    transition: all 0.2s ease;

    &:hover {
      color: var(--app-text-primary);
      background-color: var(--app-bg-hover);
    }

    :deep(.el-icon) {
      font-size: 16px;
    }
  }
}
</style>
