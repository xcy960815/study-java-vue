<template>
  <div class="not-found-page">
    <div class="not-found-card surface-card">
      <div class="not-found-page__content">
        <div class="not-found-page__code">404</div>
        <div class="not-found-page__desc">页面不存在</div>
        <div class="not-found-page__info">抱歉，您访问的页面不存在或已被删除</div>
        <el-button type="primary" @click="goHome">返回首页</el-button>
      </div>
      <div class="not-found-page__illustration">
        <img src="@/assets/images/404.svg" alt="404" class="not-found-page__image" />
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const goHome = () => {
  router.push('/')
}
</script>

<style lang="less" scoped>
.not-found-page {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100%;
  padding: 24px;
  background-color: var(--app-bg-canvas);
}

.not-found-card {
  display: flex;
  align-items: center;
  gap: 48px;
  max-width: 880px;
  width: 100%;
}

.not-found-page__content {
  flex: 1;
  min-width: 0;
}

.not-found-page__code {
  margin-bottom: 12px;
  color: var(--app-primary);
  font-size: 96px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.04em;
}

.not-found-page__desc {
  margin-bottom: 12px;
  color: var(--app-text-primary);
  font-size: 28px;
  font-weight: 600;
}

.not-found-page__info {
  margin-bottom: 24px;
  color: var(--app-text-secondary);
  font-size: 15px;
  line-height: 1.6;
}

.not-found-page__illustration {
  flex-shrink: 0;
  max-width: 320px;
}

.not-found-page__image {
  width: 100%;
  height: auto;
}

@media (max-width: 768px) {
  .not-found-card {
    flex-direction: column;
    text-align: center;
    gap: 28px;
  }

  .not-found-page__code {
    font-size: 72px;
  }

  .not-found-page__desc {
    font-size: 22px;
  }

  .not-found-page__illustration {
    max-width: 240px;
  }
}
</style>