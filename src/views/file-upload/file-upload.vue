<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1 class="page-header__title">文件上传</h1>
        <p class="page-header__desc">点击或拖拽文件到下方区域即可上传</p>
      </div>
    </header>

    <div class="surface-card max-w-[640px] w-full mx-auto">
      <el-upload
        class="file-uploader"
        drag
        :http-request="handleUploadFile"
        action="#"
        :show-file-list="false"
        :before-upload="beforeUpload"
      >
        <el-icon class="file-uploader__icon">
          <Plus />
        </el-icon>
        <div class="el-upload__text">点击或拖拽文件到此处上传</div>
      </el-upload>
      <el-progress v-if="progress > 0" :percentage="progress" class="mt-4" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { type UploadProps, type UploadRequestOptions, ElMessage } from 'element-plus'
import { Plus } from '@element-plus/icons-vue'
import { uploadModule } from '@apis'

const progress = ref(0)

/**
 * @description 上传文件前
 */
const beforeUpload: UploadProps['beforeUpload'] = (rawFile) => true

/**
 * @description 上传文件
 */
const handleUploadFile = async ({ file }: UploadRequestOptions) => {
  progress.value = 0
  const formData = new FormData()
  formData.append('file', file)
  await uploadModule.uploadFile(formData, (progressEvent) => {
    if (progressEvent.total) {
      progress.value = Math.round((progressEvent.loaded / progressEvent.total) * 100)
    }
  })
  progress.value = 100
  ElMessage.success('上传成功')
}
</script>

<style lang="less" scoped>
.file-uploader {
  width: 100%;

  :deep(.el-upload) {
    width: 100%;
  }

  :deep(.el-upload-dragger) {
    width: 100%;
    padding: 48px 24px;
    border: 1px dashed var(--app-border);
    border-radius: 12px;
    background: transparent;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition:
      border-color 0.2s,
      background-color 0.2s;

    &:hover {
      border-color: var(--app-primary);
      background: var(--app-primary-soft);
    }
  }

  :deep(.el-upload__text) {
    color: var(--app-text-secondary);
  }
}

.file-uploader__icon {
  font-size: 40px;
  color: var(--app-text-muted);
  margin-bottom: 12px;
}
</style>
