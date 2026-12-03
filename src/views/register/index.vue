<template>
  <div class="auth-page min-h-screen grid lg:grid-cols-[1.05fr_0.95fr]">
    <aside class="auth-brand hidden lg:flex flex-col justify-between p-12 relative overflow-hidden">
      <div class="auth-brand__header flex items-center gap-3">
        <div class="auth-brand__logo" aria-hidden="true">{{ brandMark }}</div>
        <span class="auth-brand__title text-lg font-semibold text-white">{{ viteAppTitle || 'Study Java' }}</span>
      </div>

      <div class="auth-brand__main">
        <h2 class="auth-brand__headline">创建工作台账号</h2>
        <p class="auth-brand__subtitle">注册后即可使用权限体系、业务模块与运维工具，进入统一后台。</p>
        <ul class="auth-brand__tags">
          <li>RBAC 精细权限管控</li>
          <li>业务数据与订单流转</li>
          <li>实时监控与 DeepSeek 对话</li>
        </ul>
      </div>

      <p class="auth-brand__stack text-sm text-white/45">Vue 3 · Element Plus · TypeScript</p>
    </aside>

    <section class="auth-panel relative flex flex-col items-center justify-center p-6 sm:p-10">
      <button
        type="button"
        class="auth-theme-toggle"
        aria-label="切换亮暗模式"
        @click="setMode(isDark ? 'light' : 'dark')"
      >
        <el-icon :size="18">
          <Sunny v-if="isDark" />
          <Moon v-else />
        </el-icon>
      </button>

      <div class="auth-mobile-brand lg:hidden mb-6 flex items-center justify-center gap-2">
        <div class="auth-mobile-brand__logo" aria-hidden="true">{{ brandMark }}</div>
        <span class="text-base font-semibold">{{ viteAppTitle || 'Study Java' }}</span>
      </div>

      <el-form
        ref="registerFormRef"
        :model="registerFormData"
        label-position="top"
        size="large"
        class="auth-form-card max-w-[420px] w-full"
      >
        <h3 class="auth-form-title">注册</h3>

        <el-form-item label="账号" prop="username">
          <el-input
            v-model="registerFormData.username"
            type="text"
            auto-complete="off"
            placeholder="请输入账号"
          >
            <template #prefix>
              <el-icon class="el-input__icon"><User /></el-icon>
            </template>
          </el-input>
        </el-form-item>

        <el-form-item label="密码" prop="password">
          <el-input
            v-model="registerFormData.password"
            :type="passwordInputType"
            auto-complete="off"
            placeholder="请输入密码"
          >
            <template #prefix>
              <el-icon class="el-input__icon"><Lock /></el-icon>
            </template>
            <template #suffix>
              <el-icon class="password-toggle" @click="handleClickPasswordIcon">
                <View v-show="showVievIcon" />
                <Hide v-show="showHideIcon" />
              </el-icon>
            </template>
          </el-input>
        </el-form-item>

        <el-form-item label="确认密码" prop="confirmPassword">
          <el-input
            v-model="registerFormData.confirmPassword"
            :type="passwordInputType"
            auto-complete="off"
            placeholder="请再次输入密码"
          />
        </el-form-item>

        <el-form-item label="验证码" prop="captcha">
          <div class="grid grid-cols-[1fr_116px] gap-3 w-full">
            <el-input
              v-model="registerFormData.captcha"
              placeholder="请输入验证码"
              maxlength="4"
              @keyup.enter="handleRegister"
            />
            <el-image
              class="h-10 rounded-lg border border-[var(--app-border)] overflow-hidden cursor-pointer"
              :src="captchaUrl"
              fit="fill"
              @click="handleGetCaptcha"
            >
              <template #error>
                <span class="captcha-placeholder text-xs">点击刷新</span>
              </template>
              <template #placeholder>
                <span class="captcha-placeholder text-xs">{{ captchaLoading ? '加载中' : '' }}</span>
              </template>
            </el-image>
          </div>
        </el-form-item>

        <div class="auth-form-extra flex justify-end items-center text-sm mb-1">
          <router-link class="auth-link" to="/login">已有账号？去登录</router-link>
        </div>

        <el-form-item class="auth-submit-item">
          <el-button
            ref="registerButtonRef"
            class="w-full"
            :disabled="registerButtonDisabled"
            :loading="registering"
            size="large"
            type="primary"
            @click="handleRegister"
          >
            {{ registering ? '注 册 中...' : '注 册' }}
          </el-button>
        </el-form-item>
      </el-form>
    </section>
  </div>
</template>

<script lang="ts" setup>
import type { FormInstance, ButtonInstance } from 'element-plus'
import { ElMessage } from 'element-plus'
import { onMounted, reactive, ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { Lock, User, View, Hide, Moon, Sunny } from '@element-plus/icons-vue'
import { loginModule } from '@apis'
import { useLoginButtonAnimation } from '@/composables/useLoginButtonAnimation'
import { useSystemTheme } from '@/utils/system-style'
import type { RegisterRequestDto } from '@/apis/login'

const { isDark, setMode } = useSystemTheme()

const viteAppTitle = import.meta.env.VITE_APP_TITLE
const brandMark = computed(() => {
  const title = (viteAppTitle ?? '').trim()
  return title ? title.charAt(0).toUpperCase() : 'SJ'
})

const router = useRouter()
const registering = ref(false)

const registerFormData = reactive<RegisterRequestDto>({
  username: '',
  password: '',
  confirmPassword: '',
  captchaId: '',
  captcha: '',
})

const passwordInputType = ref('password')

const showHideIcon = computed(() => passwordInputType.value === 'text')
const showVievIcon = computed(() => passwordInputType.value === 'password')

const registerButtonDisabled = computed(
  () =>
    !registerFormData.username ||
    !registerFormData.password ||
    !registerFormData.confirmPassword ||
    !registerFormData.captcha ||
    registerFormData.captcha.length !== 4
)

const handleClickPasswordIcon = () => {
  passwordInputType.value = passwordInputType.value === 'password' ? 'text' : 'password'
}

const registerFormRef = ref<FormInstance>()
const registerButtonRef = ref<ButtonInstance>()

const handleRegister = async () => {
  if (registerFormData.password !== registerFormData.confirmPassword) {
    ElMessage.error('两次输入的密码不一致')
    return
  }

  registering.value = true
  const registerData = { ...registerFormData }

  await loginModule
    .register(registerData)
    .then(() => {
      ElMessage.success('注册成功，请登录')
      router.replace('/login')
    })
    .catch(() => {
      handleGetCaptcha()
    })
    .finally(() => {
      registering.value = false
    })
}

const captchaUrl = ref('')
const captchaLoading = ref(false)
const handleGetCaptcha = async () => {
  captchaLoading.value = true
  const captchaRes = await loginModule.getCaptcha().finally(() => {
    captchaLoading.value = false
  })

  registerFormData.captchaId = captchaRes.captchaId
  captchaUrl.value = captchaRes.captchaImage
}

useLoginButtonAnimation(registerButtonDisabled, registerButtonRef)

onMounted(() => {
  handleGetCaptcha()
})
</script>

<style lang="less" scoped>
.auth-page {
  --auth-brand-bg: #0f1420;
}

.auth-brand {
  color: #fff;
  background: var(--auth-brand-bg);

  &::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(255, 255, 255, 0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255, 255, 255, 0.04) 1px, transparent 1px);
    background-size: 32px 32px;
    pointer-events: none;
  }

  &::after {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(
        circle at 0% 100%,
        color-mix(in srgb, var(--app-primary) 22%, transparent),
        transparent 55%
      ),
      radial-gradient(
        circle at 100% 0%,
        color-mix(in srgb, var(--app-primary) 22%, transparent),
        transparent 55%
      );
    pointer-events: none;
  }

  > * {
    position: relative;
    z-index: 1;
  }
}

.auth-brand__logo {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 600;
  color: #fff;
  background: var(--app-primary);
  box-shadow: 0 8px 24px color-mix(in srgb, var(--app-primary) 40%, transparent);
}

.auth-brand__headline {
  margin: 0 0 12px;
  font-size: 28px;
  font-weight: 600;
  line-height: 1.35;
  letter-spacing: -0.02em;
}

.auth-brand__subtitle {
  margin: 0 0 24px;
  max-width: 400px;
  font-size: 14px;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.58);
}

.auth-brand__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 0;
  padding: 0;
  list-style: none;

  li {
    padding: 6px 12px;
    font-size: 13px;
    border-radius: 999px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(255, 255, 255, 0.06);
    color: rgba(255, 255, 255, 0.82);
  }
}

.auth-panel {
  background: var(--app-bg-canvas);
}

.auth-theme-toggle {
  position: absolute;
  top: 20px;
  right: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border: 1px solid var(--app-border);
  border-radius: 10px;
  background: var(--app-bg-surface);
  color: var(--app-text-secondary);
  cursor: pointer;
  transition: background 0.2s;

  &:hover {
    background: var(--app-bg-hover, rgba(15, 23, 42, 0.04));
  }
}

.auth-mobile-brand__logo {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 8px;
  font-size: 12px;
  font-weight: 600;
  color: #fff;
  background: var(--app-primary);
}

.auth-mobile-brand {
  color: var(--app-text-primary);
}

.auth-form-card {
  background: var(--app-bg-surface);
  border: 1px solid var(--app-border);
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 12px 32px rgba(15, 23, 42, 0.06);
}

.auth-form-title {
  margin: 0 0 24px;
  font-size: 22px;
  font-weight: 600;
  color: var(--app-text-primary);
  letter-spacing: -0.01em;
}

.password-toggle {
  cursor: pointer;
}

.captcha-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  color: var(--app-text-muted);
}

.auth-link {
  color: var(--app-primary);
  text-decoration: none;

  &:hover {
    opacity: 0.85;
  }
}

.auth-submit-item {
  margin-bottom: 0;
}
</style>