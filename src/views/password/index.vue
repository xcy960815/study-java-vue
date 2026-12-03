<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1 class="page-header__title">修改密码</h1>
        <p class="page-header__desc">定期更换高强度密码以保障账号安全</p>
      </div>
    </header>

    <div class="password-page__body">
      <div class="password-card surface-card">
        <ChangePasswordForm />
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import ChangePasswordForm from '@/components/change-password-form/index.vue'
</script>

<style lang="less" scoped>
.password-page__body {
  display: flex;
  justify-content: center;
}

.password-card {
  max-width: 540px;
  width: 100%;
}
</style>