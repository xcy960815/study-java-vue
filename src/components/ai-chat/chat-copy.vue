<template>
  <button type="button" class="chat-copy" @click="copyToClipboard()">
    <copy
      v-show="buttonnStatu === 'copy'"
      theme="outline"
      :size="14"
      fill="currentColor"
    />
    <loading
      class="rotate"
      v-show="buttonnStatu === 'loading'"
      theme="outline"
      :size="14"
      fill="currentColor"
    />
    <check-one
      v-show="buttonnStatu === 'success'"
      theme="outline"
      :size="14"
      fill="currentColor"
    />
    <close-one
      v-show="buttonnStatu === 'error'"
      theme="outline"
      :size="14"
      fill="currentColor"
    />
    <span class="chat-copy__tip">{{ buttonnStatusTips[buttonnStatu] }}</span>
  </button>
</template>
<script setup lang="ts">
import { Copy, Loading, CheckOne, CloseOne } from '@icon-park/vue-next'
import { ref } from 'vue'

const porps = defineProps<{ content: string }>()

const buttonnStatusTips = {
  copy: '复制全文',
  loading: '',
  success: '已复制到剪贴板！',
  error: '复制失败！',
}

/**
 * 按钮状态
 */
const buttonnStatu = ref<'copy' | 'loading' | 'success' | 'error'>('copy')

/**
 * 复制到剪切板
 * @param {string} content 复制内容
 */
const copyToClipboard = (content: string = porps.content) => {
  buttonnStatu.value = 'loading'
  navigator.clipboard
    .writeText(content)
    .then(() => setTimeout(() => (buttonnStatu.value = 'success'), 150))
    .catch(() => (buttonnStatu.value = 'error'))
    .finally(() => setTimeout(() => (buttonnStatu.value = 'copy'), 1500))
}
</script>

<style lang="less" scoped>
@keyframes spin {
  0% {
    transform: rotate(0deg);
  }

  100% {
    transform: rotate(360deg);
  }
}

.chat-copy {
  display: flex;
  align-items: center;
  cursor: pointer;
  border: none;
  background: transparent;
  padding: 0;
  color: var(--app-text-muted);

  &:hover {
    color: var(--app-text-primary);
  }
}

.chat-copy__tip {
  font-size: 12px;
  margin-left: 2px;
  line-height: 1;
}

.rotate {
  animation: spin 2s linear infinite;
}
</style>
