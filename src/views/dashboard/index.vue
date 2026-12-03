<template>
  <div v-loading="statsLoading" class="page-shell">
    <header class="page-header">
      <div>
        <h2 class="page-header__title">{{ greeting }}，{{ userInfo.nickName }}</h2>
        <p class="page-header__desc">欢迎回到工作台，这是今天的概览</p>
      </div>
    </header>

    <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-4">
      <div class="stat-card surface-card">
        <div class="stat-card__icon is-blue">
          <el-icon :size="24"><ShoppingCart /></el-icon>
        </div>
        <div>
          <p class="stat-card__label">昨日订单总数</p>
          <p class="stat-card__value tabular-nums">{{ dailyReport.totalOrders }}</p>
        </div>
      </div>
      <div class="stat-card surface-card">
        <div class="stat-card__icon is-green">
          <el-icon :size="24"><Coin /></el-icon>
        </div>
        <div>
          <p class="stat-card__label">昨日销售总额</p>
          <p class="stat-card__value tabular-nums">¥ {{ dailyReport.totalRevenue }}</p>
        </div>
      </div>
      <div v-if="canQueryOrder" class="stat-card surface-card">
        <div class="stat-card__icon is-orange">
          <el-icon :size="24"><Tickets /></el-icon>
        </div>
        <div>
          <p class="stat-card__label">订单总数</p>
          <p class="stat-card__value tabular-nums">{{ orderTotal }}</p>
        </div>
      </div>
      <div v-if="canQueryGoods" class="stat-card surface-card">
        <div class="stat-card__icon is-purple">
          <el-icon :size="24"><Goods /></el-icon>
        </div>
        <div>
          <p class="stat-card__label">商品总数</p>
          <p class="stat-card__value tabular-nums">{{ goodsTotal }}</p>
        </div>
      </div>
    </div>

    <div class="grid grid-cols-1 xl:grid-cols-2 gap-4">
      <div v-if="canQueryOrder" class="surface-card">
        <h3 class="chart-card__title">订单状态分布</h3>
        <div v-show="orderStatusPieData.length > 0" ref="statusChartRef" class="chart-card__container"></div>
        <el-empty v-if="orderStatusPieData.length === 0" description="暂无订单数据" :image-size="60" />
      </div>
      <div v-if="canQueryGoods" class="surface-card">
        <h3 class="chart-card__title">商品库存 TOP 8</h3>
        <div v-show="topStockGoods.length > 0" ref="stockChartRef" class="chart-card__container"></div>
        <el-empty v-if="topStockGoods.length === 0" description="暂无商品数据" :image-size="60" />
      </div>
    </div>

    <div v-if="canQueryOrder" class="table-card">
      <div class="flex items-center justify-between">
        <h3 class="chart-card__title mb-0">最近订单</h3>
        <el-button link type="primary" @click="router.push('/order/list')">查看全部</el-button>
      </div>
      <el-table :data="recentOrders">
        <el-table-column align="center" prop="orderNo" label="订单号" min-width="180" />
        <el-table-column align="center" prop="userName" label="收货人" min-width="90" />
        <el-table-column align="center" prop="totalPrice" label="金额" min-width="90">
          <template #default="{ row }">¥ {{ row.totalPrice }}</template>
        </el-table-column>
        <el-table-column align="center" label="订单状态" min-width="90">
          <template #default="{ row }">
            <el-tag :type="getOrderStatusMeta(row.orderStatus).tagType">
              {{ getOrderStatusMeta(row.orderStatus).label }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column align="center" prop="createTime" label="创建时间" min-width="160" />
      </el-table>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { computed, onMounted, watch } from 'vue'
import { useRouter } from 'vue-router'
import type { EChartsOption } from 'echarts'
import { Coin, Goods, ShoppingCart, Tickets } from '@element-plus/icons-vue'
import { useUserInfoStore } from '@store'
import { useChart } from '@/composables/useChart'
import { useDashboardStats } from '@/composables/useDashboardStats'
import { ORDER_STATUS_PIE_COLORS, getGreeting } from '@/utils/dashboard-stats'
import { getOrderStatusMeta } from '@/utils/order-workflow'
import { useSystemTheme } from '@/utils/system-style'

const router = useRouter()
const userInfoStore = useUserInfoStore()
const userInfo = computed(() => userInfoStore.$state)
const { isDark, resolvedPrimaryColor } = useSystemTheme()

const {
  canQueryOrder,
  canQueryGoods,
  statsLoading,
  dailyReport,
  orderTotal,
  goodsTotal,
  orderStatusPieData,
  topStockGoods,
  recentOrders,
  loadDashboardStats,
} = useDashboardStats()

const greeting = computed(() => getGreeting(new Date().getHours()))

const appCssColor = (name: string, fallback: string) =>
  getComputedStyle(document.documentElement).getPropertyValue(name).trim() || fallback

const chartPalette = () => ({
  textSecondary: appCssColor('--app-text-secondary', '#475569'),
  border: appCssColor('--app-border', '#e2e8f0'),
  surface: appCssColor('--app-bg-surface', '#ffffff'),
  primary: resolvedPrimaryColor.value,
})

const buildStatusPieOption = (): EChartsOption => {
  const { textSecondary, surface } = chartPalette()
  return {
    tooltip: { trigger: 'item' },
    legend: { bottom: 0, type: 'scroll', textStyle: { color: textSecondary } },
    color: ORDER_STATUS_PIE_COLORS,
    series: [
      {
        type: 'pie',
        radius: ['45%', '70%'],
        center: ['50%', '45%'],
        avoidLabelOverlap: true,
        itemStyle: { borderRadius: 4, borderColor: surface, borderWidth: 2 },
        label: { show: false },
        data: [],
      },
    ],
  }
}

const buildStockBarOption = (): EChartsOption => {
  const { textSecondary, border, primary } = chartPalette()
  return {
    tooltip: { trigger: 'axis', axisPointer: { type: 'shadow' } },
    grid: { left: 8, right: 16, top: 8, bottom: 8, containLabel: true },
    xAxis: {
      type: 'value',
      axisLabel: { color: textSecondary },
      splitLine: { lineStyle: { color: border } },
    },
    yAxis: {
      type: 'category',
      inverse: true,
      axisLabel: { color: textSecondary, width: 90, overflow: 'truncate' },
      axisLine: { lineStyle: { color: border } },
      data: [],
    },
    series: [{ type: 'bar', barMaxWidth: 20, itemStyle: { color: primary }, data: [] }],
  }
}

const { chartRef: statusChartRef, setOption: setStatusOption } = useChart(buildStatusPieOption)
const { chartRef: stockChartRef, setOption: setStockOption } = useChart(buildStockBarOption)

const syncStatusChart = () => {
  setStatusOption({
    ...buildStatusPieOption(),
    series: [{ data: orderStatusPieData.value }],
  })
}

const syncStockChart = () => {
  const data = topStockGoods.value
  setStockOption({
    ...buildStockBarOption(),
    yAxis: { data: data.map((item) => item.name) },
    series: [{ data: data.map((item) => item.value) }],
  })
}

watch(orderStatusPieData, syncStatusChart)
watch(topStockGoods, syncStockChart)
watch([isDark, resolvedPrimaryColor], () => {
  syncStatusChart()
  syncStockChart()
})

onMounted(() => {
  loadDashboardStats()
})
</script>

<style lang="less" scoped>
.stat-card {
  display: flex;
  align-items: center;
  gap: 16px;
  border-radius: 10px;
  transition: border-color 0.2s ease;

  &:hover {
    border-color: var(--app-primary-border);
  }
}

.stat-card__icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  min-width: 44px;
  border-radius: 12px;

  &.is-blue {
    background-color: var(--el-color-primary-light-8);
    color: var(--el-color-primary);
  }

  &.is-green {
    background-color: var(--el-color-success-light-8);
    color: var(--el-color-success);
  }

  &.is-orange {
    background-color: var(--el-color-warning-light-8);
    color: var(--el-color-warning);
  }

  &.is-purple {
    background-color: var(--el-color-info-light-8);
    color: var(--el-color-info);
  }
}

.stat-card__label {
  margin: 0;
  font-size: 14px;
  color: var(--app-text-secondary);
}

.stat-card__value {
  margin: 4px 0 0;
  font-size: 28px;
  font-weight: 700;
  color: var(--app-text-primary);
}

.chart-card__title {
  margin: 0 0 12px;
  font-size: 16px;
  font-weight: 600;
  color: var(--app-text-primary);

  &.mb-0 {
    margin-bottom: 0;
  }
}

.chart-card__container {
  height: 320px;
}
</style>