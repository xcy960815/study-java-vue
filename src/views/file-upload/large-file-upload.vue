<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1 class="page-header__title">大文件分片上传</h1>
        <p class="page-header__desc">大文件将自动分片上传，可在下方查看进度</p>
      </div>
    </header>

    <div class="surface-card max-w-[640px] w-full mx-auto">
      <el-upload
        class="file-uploader"
        drag
        :http-request="handleUploadFile"
        action="#"
        :show-file-list="false"
      >
        <el-icon class="file-uploader__icon">
          <Plus />
        </el-icon>
        <div class="el-upload__text">点击或拖拽文件到此处上传</div>
      </el-upload>
      <el-progress
        v-if="progress > 0"
        :percentage="progress"
        :color="progressColors"
        class="mt-4"
      />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { type UploadRequestOptions, ElMessage } from 'element-plus'
import { AxiosError } from 'axios'
import { Plus } from '@element-plus/icons-vue'
import { uploadModule } from '@apis'

const progress = ref(0)
const progressColors = [
  { color: '#f56c6c', percentage: 20 },
  { color: '#e6a23c', percentage: 40 },
  { color: '#5cb87a', percentage: 60 },
  { color: '#1989fa', percentage: 80 },
  { color: '#6f7ad3', percentage: 100 },
]

const handleUploadFile = async ({ file }: UploadRequestOptions) => {
  progress.value = 0
  try {
    await uploadModule.uploadLargeFile(file, (percent) => {
      progress.value = percent
    })
    progress.value = 100
    ElMessage.success('全部分片上传完成')
  } catch (error) {
    if (error instanceof Error && !(error instanceof AxiosError)) {
      ElMessage.error(error.message)
    }
    throw error
  }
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
