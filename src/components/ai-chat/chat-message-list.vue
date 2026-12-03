<template>
  <div>
    <transition-group name="conversation-fade">
      <div
        v-for="conversation of conversationList"
        :key="conversation.messageId"
        class="history-conversation group flex flex-col rounded-xl px-4 py-3.5 mb-3"
        :class="conversation.role === 'user' ? 'is-user' : 'is-assistant'"
      >
        <div class="flex justify-between items-center mb-2">
          <div class="history-conversation__role">
            {{ getRoleAlias(conversation.role) }}：
          </div>
          <chat-copy
            class="invisible group-hover:visible transition-opacity duration-200"
            :content="conversation.content"
          />
        </div>
        <div class="answer-wrapper flex-1">
          <chat-thinking v-if="conversation.thinking" />
          <div
            class="prose-wrapper flex flex-col text-sm leading-relaxed"
            v-html="renderContent(conversation.content)"
          ></div>
        </div>
      </div>
    </transition-group>
  </div>
</template>

<script lang="ts" setup>
import type { PropType } from 'vue'

import ChatThinking from './chat-thinking.vue'
import ChatCopy from './chat-copy.vue'

const defaultRoleAlias: Record<AI.Role, string> = {
  user: 'ME',
  assistant: 'ChatGPT',
  system: 'System',
  tool: 'Tool',
  function: 'Function',
}

const props = defineProps({
  conversationList: {
    type: Array as PropType<AI.Conversation[]>,
    default: () => [],
    required: true,
  },
  roleAlias: {
    type: Object as PropType<Partial<Record<AI.Role, string>>>,
    default: () => ({
      user: 'ME',
      assistant: 'ChatGPT',
      system: 'System',
    }),
  },
  renderContent: {
    type: Function as PropType<AI.ContentTransformer>,
    required: true,
  },
})

const getRoleAlias = (role: AI.Role): string => {
  return props.roleAlias[role] || defaultRoleAlias[role] || role
}
</script>

<style lang="scss" scoped>
.history-conversation {
  &.is-user {
    background: color-mix(in srgb, var(--app-primary) 7%, var(--app-bg-surface));
    border: 1px solid var(--app-primary-border);
  }

  &.is-assistant {
    background: var(--app-bg-subtle);
    border: 1px solid var(--app-border-subtle);
  }

  &__role {
    font-weight: 700;
    color: var(--app-text-primary);
  }
}

.prose-wrapper {
  max-width: none;
  color: var(--app-text-secondary);

  :deep(h1),
  :deep(h2),
  :deep(h3),
  :deep(h4),
  :deep(h5),
  :deep(h6) {
    font-weight: 700;
    color: var(--app-text-primary);
    margin-bottom: 1rem;
  }

  :deep(h1) {
    font-size: 1.5rem;
  }

  :deep(h2) {
    font-size: 1.25rem;
  }

  :deep(h3) {
    font-size: 1.125rem;
  }

  :deep(h4) {
    font-size: 1rem;
  }

  :deep(h5) {
    font-size: 0.875rem;
  }

  :deep(h6) {
    font-size: 0.75rem;
  }

  :deep(ul),
  :deep(ol) {
    padding-left: 1.5rem;
    margin: 1rem 0;
  }

  :deep(ul li) {
    line-height: 1.75;
    list-style: disc;
  }

  :deep(ol li) {
    line-height: 1.75;
    list-style: decimal;
  }

  :deep(li > code),
  :deep(p > code) {
    background: var(--app-bg-surface);
    padding: 0.125rem 0.375rem;
    border-radius: 4px;
    font-size: 0.875rem;
  }

  :deep(p) {
    line-height: 1.75;
    margin: 1rem 0;
  }

  :deep(p img) {
    display: inline-block;
    max-width: 100%;
    margin: 0.5rem 0;
  }

  :deep(blockquote) {
    padding-left: 1rem;
    border-left: 4px solid var(--app-border);
    background: var(--app-bg-subtle);
    color: var(--app-text-secondary);
    margin: 1rem 0;
  }

  :deep(a) {
    color: var(--app-primary);
    font-weight: 500;
    text-decoration: underline;
  }

  :deep(table) {
    width: 100%;
    border-collapse: collapse;
    margin: 1rem 0;
  }

  :deep(th),
  :deep(td) {
    padding: 0.5rem;
    text-align: left;
    border: 1px solid var(--app-border);
  }

  :deep(th) {
    background: var(--app-bg-surface);
    font-weight: 700;
  }

  :deep(pre) {
    margin: 1rem 0;
    overflow-x: auto;
    border-radius: 8px;
  }

  :deep(code) {
    font-family: var(--app-font-mono);
    font-size: 0.875rem;
  }

  :deep(hr) {
    margin: 1.5rem 0;
    border-top: 1px solid var(--app-border);
  }
}

.conversation-fade-enter-active,
.conversation-fade-leave-active {
  @apply transition-all duration-300;
}

.conversation-fade-enter-from,
.conversation-fade-leave-to {
  @apply opacity-0 transform translate-y-4;
}
</style>
