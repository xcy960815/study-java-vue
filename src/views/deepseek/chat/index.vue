<template>
  <div class="page-shell">
    <div class="chat-shell surface-card">
      <div class="chat-model-bar">
        {{ model || '请从模型列表选择要对话的模型' }}
      </div>
      <ai-chat
        class="flex-1 min-h-0"
        :role-alias="roleAlias"
        @completions="sendMessage"
        @cancel-conversation="cancelConversation"
        :conversation-list="conversationList"
        :current-conversation="currentConversation"
      ></ai-chat>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { useRoute } from 'vue-router'

import AiChat from '@components/ai-chat/index.vue'

import { useAiChatSession } from '@/composables/useAiChatSession'
import { useCompletions } from '@/composables/useCompletions'

defineOptions({
  name: 'DeepseekChat',
})

const route = useRoute()

const rawModel = route.query.model
const model = typeof rawModel === 'string' ? rawModel : ''

const { Completions } = useCompletions()
const deepseekModel = new Completions({
  apiKey: '',
  apiBaseUrl: import.meta.env.VITE_API_DOMAIN_PREFIX,
  completionsUrl: '/deepseek/completions',
  requestParams: {
    model: model,
  },
})

const roleAlias: Partial<Record<AI.Role, string>> = {
  user: 'ME',
  assistant: 'DeepSeek',
  system: 'System',
}

const { conversationList, currentConversation, sendMessage, cancelConversation } = useAiChatSession(
  {
    model: deepseekModel,
    getCompletionsOptions: () => ({
      systemMessage: '你是一个聊天机器人',
      requestParams: {
        model,
      },
    }),
    onError: (error) => {
      console.error('DeepSeek conversation failed:', error)
    },
  }
)
</script>
<style lang="less" scoped>
.chat-shell {
  height: calc(100vh - 104px);
  min-height: 520px;
  padding: 0;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.chat-model-bar {
  flex-shrink: 0;
  padding: 12px 24px;
  border-bottom: 1px solid var(--app-border);
  color: var(--app-text-secondary);
  font-size: 13px;
}
</style>
