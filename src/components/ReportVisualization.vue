<template>
  <div class="report-visualization">
    <!-- 报表概览卡片 -->
    <div class="overview-cards">
      <el-card class="overview-card income-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><Wallet /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">总收入</div>
            <div class="card-value income-value">¥{{ formatAmount(reportData?.total_income || 0) }}</div>
            <div class="card-change" v-if="reportData?.comparison">
              <span :class="{ 'positive': reportData.comparison.income_change > 0, 'negative': reportData.comparison.income_change < 0 }">
                {{ reportData.comparison.income_change > 0 ? '+' : '' }}{{ reportData.comparison.income_change }}%
              </span>
              <span class="change-label">较上期</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card expense-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><ShoppingCart /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">总支出</div>
            <div class="card-value expense-value">¥{{ formatAmount(reportData?.total_expense || 0) }}</div>
            <div class="card-change" v-if="reportData?.comparison">
              <span :class="{ 'positive': reportData.comparison.expense_change < 0, 'negative': reportData.comparison.expense_change > 0 }">
                {{ reportData.comparison.expense_change > 0 ? '+' : '' }}{{ reportData.comparison.expense_change }}%
              </span>
              <span class="change-label">较上期</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card balance-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><TrendCharts /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">净余额</div>
            <div class="card-value balance-value">¥{{ formatAmount(reportData?.balance || 0) }}</div>
            <div class="card-change" v-if="reportData?.comparison">
              <span :class="{ 'positive': reportData.comparison.balance_change > 0, 'negative': reportData.comparison.balance_change < 0 }">
                {{ reportData.comparison.balance_change > 0 ? '+' : '' }}{{ reportData.comparison.balance_change }}%
              </span>
              <span class="change-label">较上期</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card count-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><Document /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">交易类型数</div>
            <div class="card-value count-value">{{ categoryDetails.length }}</div>
            <div class="card-period">{{ reportData?.period || '' }}</div>
          </div>
        </div>
      </el-card>
    </div>

    <!-- 分类详情图表区域 -->
    <div class="category-charts-container">
      <!-- 收入分类占比饼图 -->
      <el-card class="chart-card">
        <div class="chart-header">
          <h3 class="chart-title">收入分类占比</h3>
        </div>
        <div class="chart-content">
          <v-chart :option="incomePieOption" autoresize />
        </div>
      </el-card>

      <!-- 支出分类占比饼图 -->
      <el-card class="chart-card">
        <div class="chart-header">
          <h3 class="chart-title">支出分类占比</h3>
        </div>
        <div class="chart-content">
          <v-chart :option="expensePieOption" autoresize />
        </div>
      </el-card>

      <!-- 分类收支对比图表 -->
      <el-card class="chart-card chart-card-full">
        <div class="chart-header">
          <h3 class="chart-title">分类收支对比</h3>
        </div>
        <div class="chart-content">
          <v-chart :option="comparisonChartOption" autoresize />
        </div>
      </el-card>
    </div>

    <!-- 分类详情表格 -->
    <el-card class="detail-card">
      <div class="card-header">
        <h3 class="card-title">分类详情</h3>
      </div>
      <el-table :data="categoryDetails" border stripe style="width: 100%">
        <el-table-column prop="category" label="分类" width="120" align="center" />
        <el-table-column prop="income" label="收入" width="120" align="right">
          <template #default="scope">
            {{ formatAmount(scope.row.income) }}
          </template>
        </el-table-column>
        <el-table-column prop="expense" label="支出" width="120" align="right">
          <template #default="scope">
            {{ formatAmount(scope.row.expense) }}
          </template>
        </el-table-column>
        <el-table-column prop="income_percentage" label="收入占比" width="120" align="center">
          <template #default="scope">
            {{ formatPercentage(scope.row.income_percentage) }}
          </template>
        </el-table-column>
        <el-table-column prop="expense_percentage" label="支出占比" width="120" align="center">
          <template #default="scope">
            {{ formatPercentage(scope.row.expense_percentage) }}
          </template>
        </el-table-column>
        <el-table-column prop="count" label="交易笔数" width="100" align="center" />
      </el-table>
    </el-card>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { PieChart, BarChart, LineChart } from 'echarts/charts'
import {
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent
} from 'echarts/components'
import VChart from 'vue-echarts'
import { Wallet, ShoppingCart, TrendCharts, Document } from '@element-plus/icons-vue'

// 注册必要的组件
use([
  CanvasRenderer,
  PieChart,
  BarChart,
  LineChart,
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent
])

// 定义props
const props = defineProps({
  reportData: {
    type: Object,
    required: true
  }
})



// 格式化金额
const formatAmount = (amount) => {
  return new Intl.NumberFormat('zh-CN', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  }).format(amount)
}

// 格式化百分比
const formatPercentage = (percentage) => {
  if (percentage === null || percentage === undefined || isNaN(percentage)) {
    return '0.00%'
  }
  return `${percentage.toFixed(2)}%`
}

// 计算分类详情
const categoryDetails = computed(() => {
  const categoryStats = props.reportData?.category_stats || {}
  const details = []

  for (const [category, stats] of Object.entries(categoryStats)) {
    details.push({
      category,
      income: stats.income || 0,
      expense: stats.expense || 0,
      income_percentage: stats.income_percentage || 0,
      expense_percentage: stats.expense_percentage || 0,
      count: stats.count || 0
    })
  }

  return details
})

// 收入分类饼图配置
const incomePieOption = computed(() => {
  const categoryStats = props.reportData?.category_stats || {}
  const incomeData = []

  for (const [category, stats] of Object.entries(categoryStats)) {
    if (stats.income > 0) {
      incomeData.push({
        name: category,
        value: stats.income
      })
    }
  }

  return {
    tooltip: {
      trigger: 'item',
      formatter: '{a} <br/>{b}: ¥{c} ({d}%)'
    },
    legend: {
      orient: 'vertical',
      left: 'left'
    },
    series: [
      {
        name: '收入分类',
        type: 'pie',
        radius: '50%',
        data: incomeData,
        emphasis: {
          itemStyle: {
            shadowBlur: 10,
            shadowOffsetX: 0,
            shadowColor: 'rgba(0, 0, 0, 0.5)'
          }
        }
      }
    ]
  }
})

// 支出分类饼图配置
const expensePieOption = computed(() => {
  const categoryStats = props.reportData?.category_stats || {}
  const expenseData = []

  for (const [category, stats] of Object.entries(categoryStats)) {
    if (stats.expense > 0) {
      expenseData.push({
        name: category,
        value: stats.expense
      })
    }
  }

  return {
    tooltip: {
      trigger: 'item',
      formatter: '{a} <br/>{b}: ¥{c} ({d}%)'
    },
    legend: {
      orient: 'vertical',
      left: 'left'
    },
    series: [
      {
        name: '支出分类',
        type: 'pie',
        radius: '50%',
        data: expenseData,
        emphasis: {
          itemStyle: {
            shadowBlur: 10,
            shadowOffsetX: 0,
            shadowColor: 'rgba(0, 0, 0, 0.5)'
          }
        }
      }
    ]
  }
})

// 分类收支对比图表配置
const comparisonChartOption = ref({
  tooltip: {
    trigger: 'axis',
    axisPointer: {
      type: 'shadow'
    }
  },
  legend: {
    data: ['收入', '支出']
  },
  grid: {
    left: '3%',
    right: '4%',
    bottom: '15%', // 增加底部边距，避免图例与图表重叠
    containLabel: true
  },
  xAxis: {
    type: 'category',
    data: []
  },
  yAxis: {
    type: 'value'
  },
  series: [
    {
      name: '收入',
      type: 'bar',
      data: []
    },
    {
      name: '支出',
      type: 'bar',
      data: []
    }
  ]
})

// 更新对比图表
const updateComparisonChart = () => {
  const categoryStats = props.reportData?.category_stats || {}
  const categories = []
  const incomeData = []
  const expenseData = []

  for (const [category, stats] of Object.entries(categoryStats)) {
    categories.push(category)
    incomeData.push(stats.income || 0)
    expenseData.push(stats.expense || 0)
  }

  comparisonChartOption.value = {
    tooltip: {
      trigger: 'axis',
      axisPointer: {
        type: 'shadow'
      }
    },
    legend: {
      data: ['收入', '支出']
    },
    grid: {
      left: '3%',
      right: '4%',
      bottom: '15%', // 增加底部边距，避免图例与图表重叠
      containLabel: true
    },
    xAxis: {
      type: 'category',
      data: categories
    },
    yAxis: {
      type: 'value'
    },
    series: [
      {
        name: '收入',
        type: 'bar',
        data: incomeData,
        itemStyle: {
          color: '#67C23A'
        }
      },
      {
        name: '支出',
        type: 'bar',
        data: expenseData,
        itemStyle: {
          color: '#F56C6C'
        }
      }
    ]
  }
}

// 监听报表数据变化
watch(() => props.reportData, () => {
  updateComparisonChart()
}, { immediate: true, deep: true })

// 初始化
onMounted(() => {
  updateComparisonChart()
})
</script>

<style scoped>
.report-visualization {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.overview-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 24px;
}

.overview-card {
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.overview-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px 0 rgba(0, 0, 0, 0.1);
}

.card-content {
  display: flex;
  align-items: center;
  padding: 5px;
}

.card-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  margin-right: 16px;
  font-size: 24px;
  color: #fff;
}

.income-card .card-icon {
  background-color: #67c23a;
}

.expense-card .card-icon {
  background-color: #f56c6c;
}

.balance-card .card-icon {
  background-color: #409eff;
}

.count-card .card-icon {
  background-color: #e6a23c;
}

.card-info {
  flex: 1;
}

.card-label {
  font-size: 14px;
  color: #909399;
  margin-bottom: 8px;
}

.card-value {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 5px;
}

.income-value {
  color: #67c23a;
}

.expense-value {
  color: #f56c6c;
}

.balance-value {
  color: #409eff;
}

.count-value {
  color: #e6a23c;
}

.card-change {
  display: flex;
  align-items: center;
  font-size: 12px;
}

.positive {
  color: #67c23a;
}

.negative {
  color: #f56c6c;
}

.change-label {
  margin-left: 5px;
  color: #909399;
}

.card-period {
  font-size: 12px;
  color: #909399;
  margin-top: 5px;
}

.category-charts-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 20px;
  margin-bottom: 24px;
}

.chart-card {
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.chart-card-full {
  grid-column: 1 / -1;
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #ebeef5;
}

.chart-title {
  margin: 0;
  font-size: 16px;
  font-weight: 500;
  color: #303133;
}

.chart-content {
  height: 300px;
  padding: 10px;
}

.detail-card {
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.card-header {
  padding: 16px 20px;
  border-bottom: 1px solid #ebeef5;
}

.card-title {
  margin: 0;
  font-size: 16px;
  font-weight: 500;
  color: #303133;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .overview-cards {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
  }
  
  .category-charts-container {
    grid-template-columns: 1fr;
    gap: 15px;
  }
  
  .chart-content {
    height: 250px;
  }
  
  .card-content {
    flex-direction: column;
    text-align: center;
  }
  
  .card-icon {
    margin-right: 0;
    margin-bottom: 10px;
  }
}

@media (max-width: 480px) {
  .report-visualization {
    padding: 10px;
  }
  
  .overview-cards {
    grid-template-columns: 1fr;
    gap: 10px;
  }
  
  .chart-content {
    height: 200px;
  }
}
</style>