<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1 class="page-header__title">经营报表</h1>
        <p class="page-header__desc">昨日核心订单与销售汇总数据</p>
      </div>
      <el-button @click="fetchDailyReportData">刷新</el-button>
    </header>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div class="kpi-card surface-card">
        <div class="kpi-card__icon">
          <el-icon :size="22"><Tickets /></el-icon>
        </div>
        <div>
          <p class="kpi-card__label">昨日订单总数</p>
          <p class="kpi-card__value tabular-nums">{{ dailyReportData.totalOrders }}</p>
        </div>
      </div>

      <div class="kpi-card surface-card">
        <div class="kpi-card__icon">
          <el-icon :size="22"><Coin /></el-icon>
        </div>
        <div>
          <p class="kpi-card__label">昨日销售总额</p>
          <p class="kpi-card__value tabular-nums">¥ {{ dailyReportData.totalRevenue }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { Tickets, Coin } from '@element-plus/icons-vue'
import { getDailyReportData } from '@/apis/report'

const dailyReportData = ref<DailyReportVo>({
  totalOrders: 0,
  totalRevenue: 0,
})

const fetchDailyReportData = async () => {
  try {
    const res = await getDailyReportData()
    if (res) {
      dailyReportData.value = res
    }
  } catch (error) {
    console.error('获取报表数据失败:', error)
  }
}

onMounted(() => {
  fetchDailyReportData()
})
</script>

<style lang="less" scoped>
.kpi-card {
  display: flex;
  align-items: center;
  gap: 16px;
}

.kpi-card__icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  min-width: 44px;
  border-radius: 12px;
  background: var(--app-primary-soft);
  color: var(--app-primary);
}

.kpi-card__label {
  margin: 0;
  font-size: 13px;
  color: var(--app-text-secondary);
}

.kpi-card__value {
  margin: 4px 0 0;
  font-size: 28px;
  font-weight: 700;
  color: var(--app-text-primary);
}
</style>
