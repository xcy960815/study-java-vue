<template>
  <el-aside id="sidebarContainer" class="layout-side-container">
    <h4 class="layout-side-title" :class="{ 'is-collapse': isCollapse }">
      <span class="layout-side-title__badge">{{ titleMark }}</span>
      <span v-show="!isCollapse" class="layout-side-title__text">{{ viteAppTitle }}</span>
    </h4>
    <div class="layout-side-view">
      <el-menu
        class="layout-menu-view"
        :collapse="isCollapse"
        :default-active="currentRoute"
        :router="true"
      >
        <menu-item :menu-data="menuData"></menu-item>
      </el-menu>
      <div id="drap-meuline" class="drap-meuline"></div>
    </div>
  </el-aside>
</template>
<script lang="ts" setup>
import { setStyleProperty, CSS_VARIABLES } from '@/utils/system-style'
import { useSystemInfoStore } from '@store'
import MenuItem from './menu-item.vue'
import { computed, onMounted } from 'vue'
import { useRoute, useRouter, type RouteRecordRaw } from 'vue-router'
const viteAppTitle = import.meta.env.VITE_APP_TITLE
const titleMark = viteAppTitle
  .split(/[-_\s]+/)
  .filter((part) => part.length > 0)
  .map((part) => part[0].toUpperCase())
  .join('')
  .slice(0, 3)
const route = useRoute()
const router = useRouter()

const currentRoute = computed(() => {
  if (!!route.meta.hightlight) return route.meta.hightlight
  return route.fullPath
})

const systemInfoStore = useSystemInfoStore()

const isCollapse = computed(() => {
  const openMenuFlag = !systemInfoStore.getOpenMenuFlag
  return openMenuFlag
})

/**
 * 还原为树形结构（可选，视你的路由结构而定）
 * @param flatRoutes {RouteRecordRaw[]} 扁平化路由
 * @returns {RouteRecordRaw[]} 树形路由
 */
function restoreRouteTree<T extends RouteRecordRaw>(flatRoutes: T[]): T[] {
  const routeMap: Record<string, T & { children: T[] }> = {}
  const tree: T[] = []

  flatRoutes.forEach((route) => {
    routeMap[route.path] = { ...route, children: [] }
  })

  flatRoutes.forEach((route) => {
    // 通过 path 层级关系还原树
    const segments = route.path.split('/').filter(Boolean)
    if (segments.length > 1) {
      const parentPath = '/' + segments.slice(0, -1).join('/')
      if (routeMap[parentPath]) {
        routeMap[parentPath].children.push(routeMap[route.path])
        return
      }
    }
    tree.push(routeMap[route.path])
  })

  return tree
}

/**
 * 过滤路由
 * @param data {ReadonlyArray<RouteRecordRaw>} 路由
 * @returns {RouteRecordRaw[]} 菜单
 */
function filterRoutes<T extends RouteRecordRaw>(data: ReadonlyArray<T>): T[] {
  return data
    .map((node) => {
      const newNode = { ...node }
      if (newNode.children && newNode.children.length > 0) {
        newNode.children = filterRoutes(newNode.children)
      }
      return newNode
    })
    .filter((node) => node.meta && node.meta?.title && !node.meta?.hidden)
}

const menuData = computed(() => {
  const routes = router.getRoutes()
  const treeRoutes = restoreRouteTree(routes)
  return filterRoutes(treeRoutes)
})

/**
 * 初始化左侧菜单宽度
 */
const initLayoutSideContainerWidth = () => {
  const history_width = localStorage.getItem(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH) || '240px'
  if (!isCollapse.value) {
    setStyleProperty(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH, history_width)
  } else {
    setStyleProperty(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH, '64px')
  }
}
const initDrap = () => {
  // 获取dom，对左菜单进行拖拽
  const drapLine = document.getElementById('drap-meuline')!
  const sidebarContainer = document.getElementById('sidebarContainer')!
  drapLine.onmousedown = (e) => {
    e.preventDefault() // 阻止默认事件
    // 设置最大/最小宽度
    const max_width = 600
    const min_width = 54
    let mouse_x = 0 // 记录鼠标相对left盒子x轴位置
    const _e = e || window.event
    mouse_x = _e.clientX - sidebarContainer.offsetWidth
    document.onmousemove = (e_) => {
      const _e_ = e_ || window.event
      let left_width = _e_.clientX - mouse_x
      left_width = left_width < min_width ? min_width : left_width
      left_width = left_width > max_width ? max_width : left_width
      if (!isCollapse.value) {
        setStyleProperty(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH, left_width + 'px')
      }
    }
    document.onmouseup = () => {
      document.onmousemove = null
      document.onmouseup = null
      if (sidebarContainer.offsetWidth <= 64) {
        setStyleProperty(CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH, '64px')
        systemInfoStore.setOpenMenuFlag(false)
      } else {
        localStorage.setItem(
          CSS_VARIABLES.LAYOUT_SIDE_CONTAINER_WIDTH,
          sidebarContainer.offsetWidth + 'px'
        )
      }
    }
  }
}
onMounted(() => {
  initLayoutSideContainerWidth()
  initDrap()
})
</script>
<style lang="less" scoped>
.layout-side-container {
  transition: width 0.3s;
  width: var(--layout-side-container-width, 240px);
  height: 100%;
  background-color: var(--app-bg-surface);
  border-right: 1px solid var(--app-border);

  .layout-side-title {
    display: flex;
    align-items: center;
    gap: 10px;
    height: 56px;
    padding: 0 16px;
    margin: 0;
    font-weight: 600;
    font-size: 15px;
    color: var(--app-text-primary);
    background-color: var(--app-bg-surface);
    border-bottom: 1px solid var(--app-border-subtle);

    &.is-collapse {
      justify-content: center;
      padding: 0;
    }

    &__badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 28px;
      height: 28px;
      flex-shrink: 0;
      border-radius: var(--app-radius-md);
      background-color: var(--app-primary);
      color: #fff;
      font-size: 13px;
      line-height: 1;
    }

    &__text {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
  }

  .layout-side-view {
    display: flex;
    height: calc(100% - 56px);
    background-color: var(--app-bg-surface);
    transition: width 0.3s;
    position: relative;
    width: 100%;

    .drap-meuline {
      width: 3px;
      height: 100%;
      background-color: transparent;
      cursor: e-resize;
      position: absolute;
      right: 0;
      z-index: 99;
      transition: background-color 0.2s ease;

      &:hover {
        background-color: var(--app-primary);
      }
    }

    .layout-menu-view {
      background-color: var(--app-bg-surface);
      width: 100%;
      border: 0 !important;

      :deep(.el-menu) {
        border-right: none;
      }

      :deep(.el-menu-item),
      :deep(.el-sub-menu__title) {
        margin: 2px 8px;
        height: 38px;
        line-height: 38px;
        padding: 0 8px;
        border-radius: 8px;
        color: var(--app-text-secondary);

        &:hover {
          background-color: var(--app-bg-hover);
          color: var(--app-text-primary);
        }

        &.is-active {
          background-color: var(--app-primary-soft);
          color: var(--app-primary);
          font-weight: 500;
        }
      }

      &.el-menu--collapse {
        :deep(.el-menu-item),
        :deep(.el-sub-menu__title) {
          padding: 0 8px;
        }
      }
    }
  }
}
</style>
