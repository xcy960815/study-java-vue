<template>
  <div class="chat-input-container flex flex-col gap-4">
    <div class="flex-1 question-wrapper">
      <el-input
        v-model="question"
        :autosize="{ minRows: 4, maxRows: 8 }"
        class="w-full h-full text-sm"
        type="textarea"
        :maxlength="2000"
        show-word-limit
        :placeholder="placeholder"
        @keydown.enter="handleEnterKey"
      />
    </div>

    <div class="flex items-center justify-between gap-3 flex-wrap">
      <div class="flex items-center gap-2 text-xs" style="color: var(--app-text-muted)">
        <span class="hidden md:flex items-center gap-1">
          <code-icon theme="outline" :size="14" fill="currentColor" />
          <span>支持代码高亮</span>
        </span>
        <span class="hidden md:inline mx-2">|</span>
        <span class="hidden md:flex items-center gap-1">
          <info theme="outline" :size="14" fill="currentColor" />
          <span>支持 Markdown 格式</span>
        </span>
        <span class="hidden md:inline mx-2">|</span>
        <span class="flex items-center gap-1">
          <keyboard theme="outline" :size="14" fill="currentColor" />
          <span>按 Enter 发送，Shift + Enter 换行</span>
        </span>
      </div>
      <div class="flex items-center gap-3">
        <el-button
          @click="handleSubmit"
          :disabled="buttonDisabled"
          v-if="hasCompletionsButton(conversation)"
          type="primary"
          class="submit-question-button rounded-xl px-6 py-2.5"
        >
          <send theme="filled" :size="18" fill="currentColor" class="mr-1.5" />
          <span class="text-sm font-medium">发送</span>
        </el-button>
        <el-button
          @click="cancelConversation"
          v-if="hasCancelConversationButton(conversation)"
          class="cancel-button rounded-xl px-6 py-2.5"
        >
          <close-one theme="filled" :size="18" fill="currentColor" class="mr-1.5" />
          <span class="text-sm font-medium">取消</span>
        </el-button>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { Code as CodeIcon, Info, Keyboard, Send, CloseOne } from '@icon-park/vue-next'
import { ref, computed, watch, type PropType } from 'vue'
import { UAParser } from 'ua-parser-js'
import { useMagicKeys, useActiveElement } from '@vueuse/core'
import { ElMessage } from 'element-plus'

const parser = new UAParser()
const magicKeys = useMagicKeys()
const enterCommand = magicKeys['Meta+Enter']
const enterCtrl = magicKeys['Ctrl+Enter']

const props = defineProps({
  conversation: {
    type: Object as PropType<AI.Gpt.AssistantConversation | null>,
    default: () => null,
  },
  placeholder: {
    type: String,
    default: '请输入您的问题...',
  },
})

/**
 * 是否存在提交按钮
 */
const hasCompletionsButton = computed(
  () =>
    (conversation: AI.Gpt.AssistantConversation | null): boolean => {
      return !conversation
    }
)

/**
 * 是否存在取消会话按钮
 */
const hasCancelConversationButton = computed(
  () =>
    (conversation: AI.Gpt.AssistantConversation | null): boolean => {
      if (conversation && !conversation.done) return true
      return !!(conversation && conversation.thinking)
    }
)

const emits = defineEmits<{
  (event: 'send', question: string): void
  (event: 'cancel-conversation'): void
}>()

const question = ref<string>('')

/**
 * 按钮是否禁用
 */
const buttonDisabled = computed(() => {
  const trimmedQuestion = question.value.trim()
  return !trimmedQuestion || trimmedQuestion.length < 2
})

/**
 * 处理回车键
 */
const handleEnterKey = (event: Event) => {
  if ('shiftKey' in event && event.shiftKey) return
  event.preventDefault()
  if (buttonDisabled.value) return
  handleSubmit()
}

/**
 * 发送问题
 */
const handleSubmit = () => {
  if (props.conversation) return
  const trimmedQuestion = question.value.trim()
  if (trimmedQuestion.length < 2) {
    ElMessage.warning('问题太短了，请至少输入2个字符')
    return
  }
  emits('send', trimmedQuestion)
  question.value = ''
}

/**
 * 取消会话
 */
const cancelConversation = () => {
  emits('cancel-conversation')
}

/**
 * 判断是否为 MacOS
 */
const isMacos = computed(() => {
  const os = parser.getOS()
  if (!os) return false
  return os.name?.includes?.('macos')
})

const activeElement = useActiveElement()
const notUsingInput = computed(() => activeElement.value?.tagName !== 'INPUT')

watch(
  () => enterCommand.value,
  () => {
    if (!isMacos.value || notUsingInput.value) return
    if (!enterCommand.value) {
      handleSubmit()
    }
  },
  { deep: true }
)

watch(
  () => enterCtrl.value,
  () => {
    if (isMacos.value || notUsingInput.value) return
    if (!enterCtrl.value) {
      handleSubmit()
    }
  },
  { deep: true }
)
</script>

<style lang="scss" scoped>
.chat-input-container {
  background: var(--app-bg-surface);
  border: 1px solid var(--app-border);
  border-radius: 14px;
  padding: 14px 16px;
  transition: border-color 0.2s;

  &:focus-within {
    border-color: var(--app-primary);
  }
}

.question-wrapper {
  :deep(.el-textarea__inner) {
    background: transparent !important;
    border: none !important;
    box-shadow: none !important;
    outline: none !important;
    resize: none !important;
    color: var(--app-text-primary) !important;
    font-size: 1rem !important;
    padding: 0 !important;
    min-height: 96px !important;

    &::placeholder {
      color: var(--app-text-muted) !important;
    }
  }

  :deep(.el-input__count) {
    background: transparent !important;
    color: var(--app-text-muted) !important;
  }
}

.submit-question-button {
  background: var(--app-primary);
  border: none;
}

.cancel-button {
  --el-button-bg-color: var(--app-bg-subtle);
  --el-button-text-color: var(--app-text-primary);
  --el-button-border-color: var(--app-border);
  --el-button-hover-bg-color: var(--app-bg-hover);
  --el-button-hover-text-color: var(--app-text-primary);
  --el-button-hover-border-color: var(--app-border);
}
</style>
