<template>
  <el-header class="layout-header-container">
    <div class="left-panel">
      <button
        type="button"
        class="collapse-btn"
        :class="{ 'is-active': openMenuFlag }"
        @click="toggleClick"
      >
        <svg
          class="hamburger"
          viewBox="0 0 1024 1024"
          xmlns="http://www.w3.org/2000/svg"
          width="16"
          height="16"
        >
          <path
            fill="currentColor"
            d="M408 442h480c4.4 0 8-3.6 8-8v-56c0-4.4-3.6-8-8-8H408c-4.4 0-8 3.6-8 8v56c0 4.4 3.6 8 8 8zm-8 204c0 4.4 3.6 8 8 8h480c4.4 0 8-3.6 8-8v-56c0-4.4-3.6-8-8-8H408c-4.4 0-8 3.6-8 8v56zm504-486H120c-4.4 0-8 3.6-8 8v56c0 4.4 3.6 8 8 8h784c4.4 0 8-3.6 8-8v-56c0-4.4-3.6-8-8-8zm0 632H120c-4.4 0-8 3.6-8 8v56c0 4.4 3.6 8 8 8h784c4.4 0 8-3.6 8-8v-56c0-4.4-3.6-8-8-8zM142.4 642.1L298.7 519a8.84 8.84 0 0 0 0-13.9L142.4 381.9c-5.8-4.6-14.4-.5-14.4 6.9v246.3a8.9 8.9 0 0 0 14.4 7z"
          />
        </svg>
      </button>
      <el-breadcrumb separator="/">
        <el-breadcrumb-item
          v-for="(item, index) in breadcrumbs"
          :key="`${item.path}-${item.title}`"
          :to="index < breadcrumbs.length - 1 && item.path ? item.path : undefined"
        >
          {{ item.title }}
        </el-breadcrumb-item>
      </el-breadcrumb>
    </div>
    <div class="right-panel">
      <!-- 新版本提示 -->
      <update-dot></update-dot>
      <!-- 通知中心 -->
      <layout-notification></layout-notification>
      <!-- 主题 / 全屏快捷入口 -->
      <theme></theme>
      <span class="header-divider"></span>
      <el-dropdown
        trigger="click"
        popper-class="user-dropdown"
        size="default"
        @command="handleChooseItem"
      >
        <div class="user-info">
          <el-avatar class="user-avatar" :size="28" shape="square" :src="userInfo.avatar" />
          <span class="user-name">
            {{ userInfo.nickName }}
          </span>
          <el-icon class="user-caret"><ArrowDown /></el-icon>
        </div>
        <template #dropdown>
          <el-dropdown-menu>
            <el-dropdown-item disabled>
              <div class="user-profile-card">
                <el-avatar :size="40" shape="square" :src="userInfo.avatar" />
                <div class="user-profile-card__identity">
                  <span class="user-profile-card__name">{{ userInfo.nickName }}</span>
                  <span class="user-profile-card__account">@{{ userInfo.loginName }}</span>
                </div>
                <el-tag
                  :type="isAdmin ? 'danger' : 'info'"
                  size="small"
                  class="user-profile-card__tag"
                >
                  {{ isAdmin ? '管理员' : '普通用户' }}
                </el-tag>
              </div>
            </el-dropdown-item>
            <el-dropdown-item divided command="user-info">个人中心</el-dropdown-item>
            <el-dropdown-item command="change-password">修改密码</el-dropdown-item>
            <el-dropdown-item command="theme-settings">个性化设置</el-dropdown-item>
            <el-dropdown-item command="login-out">退出登录</el-dropdown-item>
          </el-dropdown-menu>
        </template>
      </el-dropdown>
      <PersonalizationDrawer></PersonalizationDrawer>
    </div>
  </el-header>
</template>

<script lang="ts" setup>
import { computed } from 'vue'
import { useUserInfoStore, useSystemInfoStore, useLoginStore } from '@store'
import { useRoute, useRouter } from 'vue-router'
import { ArrowDown } from '@element-plus/icons-vue'
import { setStyleProperty, CSS_VARIABLES, useSystemTheme } from '@/utils/system-style'
import Theme from './themen.vue'
import LayoutNotification from './notification.vue'
import UpdateDot from './update-dot.vue'
import PersonalizationDrawer from './personalization-drawer.vue'

const route = useRoute()
const router = useRouter()
const userInfoStore = useUserInfoStore()
const userInfo = computed(() => userInfoStore.$state)
const systemInfoStore = useSystemInfoStore()
const openMenuFlag = computed(() => systemInfoStore.getOpenMenuFlag)
const systemTheme = useSystemTheme()

/** 超级权限视为管理员（与 React 版判定一致） */
const isAdmin = computed(() => userInfo.value.permissions?.includes('*:*:*') ?? false)

const breadcrumbs = computed(() => {
  const items: { title: string; path: string }[] = []
  for (const record of route.matched) {
    const title = record.meta?.title
    if (!title) continue
    const prev = items[items.length - 1]
    if (prev?.title === title) continue
    items.push({ title, path: record.path })
  }
  return items
})

/**
 * 点击展开收起小图标
 */
const toggleClick = () => {
  systemInfoStore.reversalOpenMenuFlag()
  if (openMenuFlag.value) {
    const history_width = localStorage.getItem(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH) || '240px'
    setStyleProperty(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH, history_width)
  } else {
    setStyleProperty(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH, '64px')
  }
}

const loginStore = useLoginStore()

const handleChooseItem = (command: string) => {
  switch (command) {
    case 'user-info':
      router.push('/user/info')
      break
    case 'change-password':
      router.push('/password')
      break
    case 'theme-settings':
      systemTheme.drawerVisible.value = true
      break
    case 'login-out':
      loginStore.logout()
      break
  }
}
</script>

<style lang="less" scoped>
.layout-header-container {
  --el-header-height: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: var(--app-bg-surface);
  border-bottom: 1px solid var(--app-border);
  padding: 0 20px;

  .left-panel {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 0;

    .collapse-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 32px;
      height: 32px;
      padding: 0;
      border: none;
      border-radius: 8px;
      background: transparent;
      color: var(--app-text-secondary);
      cursor: pointer;
      flex-shrink: 0;

      &:hover {
        background-color: var(--app-bg-hover);
        color: var(--app-text-primary);
      }

      .hamburger {
        transition: transform 0.3s;
      }

      &.is-active .hamburger {
        transform: rotate(180deg);
      }
    }
  }

  .right-panel {
    display: flex;
    align-items: center;
    gap: 6px;

    .header-divider {
      width: 1px;
      height: 16px;
      margin: 0 4px;
      background-color: var(--app-border);
      flex-shrink: 0;
    }

    .user-info {
      display: flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      padding: 4px 8px 4px 4px;
      border-radius: 999px;
      outline: none;
      transition: background-color 0.2s;

      &:hover {
        background-color: var(--app-bg-hover);
      }

      .user-avatar {
        flex-shrink: 0;
        border-radius: 8px;
      }

      .user-name {
        color: var(--app-text-primary);
        font-size: 13px;
      }

      .user-caret {
        color: var(--app-text-muted);
        font-size: 12px;
      }
    }
  }
}
</style>

<style lang="less">
/* 用户下拉名片：popper 挂在 body 上，样式需全局书写并以 user-dropdown 归位 */
.user-dropdown.el-popper {
  .user-profile-card {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 210px;

    &__identity {
      display: flex;
      flex-direction: column;
      gap: 2px;
      min-width: 0;
    }

    &__name {
      font-size: 14px;
      font-weight: 600;
      color: var(--el-text-color-primary);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    &__account {
      font-size: 12px;
      color: var(--el-text-color-secondary);
    }

    &__tag {
      margin-left: auto;
      flex-shrink: 0;
    }
  }
}
</style>
