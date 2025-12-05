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
            <div class="card-value income-value">¥{{ formatAmount(reportData.total_income) }}</div>
            <div class="card-change" v-if="reportData.comparison">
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
            <div class="card-value expense-value">¥{{ formatAmount(reportData.total_expense) }}</div>
            <div class="card-change" v-if="reportData.comparison">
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
            <div class="card-value balance-value">¥{{ formatAmount(reportData.balance) }}</div>
            <div class="card-change" v-if="reportData.comparison">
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
            <div class="card-period">{{ reportData.period }}</div>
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
          <el-select v-model="chartType" placeholder="选择图表类型" @change="updateComparisonChart">
            <el-option label="柱状图" value="bar" />
            <el-option label="折线图" value="line" />
          </el-select>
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
        <el-table-column prop="income" label="收入" width="120" align="right" :formatter="formatAmount" />
        <el-table-column prop="expense" label="支出" width="120" align="right" :formatter="formatAmount" />
        <el-table-column prop="income_percentage" label="收入占比" width="120" align="center" :formatter="formatPercentage" />
        <el-table-column prop="expense_percentage" label="支出占比" width="120" align="center" :formatter="formatPercentage" />
        <el-table-column prop="count" label="交易笔数" width="100" align="center" />
      </el-table>
    </el-card>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { Wallet, ShoppingCart, TrendCharts, Document } from '@element-plus/icons-vue'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import {
  CanvasRenderer,
  SVGRenderer
} from 'echarts/renderers'
import {
  PieChart,
  BarChart,
  LineChart
} from 'echarts/charts'
import {
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent,
  DataZoomComponent
} from 'echarts/components'

// 注册ECharts组件
use([
  CanvasRenderer,
  SVGRenderer,
  PieChart,
  BarChart,
  LineChart,
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent,
  DataZoomComponent
])

const props = defineProps({
  reportData: {
    type: Object,
    default: () => ({
      total_income: 0,
      total_expense: 0,
      balance: 0,
      transaction_count: 0,
      period: '',
      category_stats: {},
      comparison: null
    })
  }
})

const chartType = ref('bar')

// 格式化金额
const formatAmount = (amount) => {
  return parseFloat(amount).toFixed(2)
}

// 格式化百分比
const formatPercentage = (percentage) => {
  return `${parseFloat(percentage).toFixed(2)}%`
}

// 分类详情数据
const categoryDetails = computed(() => {
  const details = []
  const categoryStats = props.reportData.category_stats || {}
  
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

// 收入分类占比饼图配置
const incomePieOption = computed(() => {
  const categoryStats = props.reportData.category_stats || {}
  const incomeData = []
  const totalIncome = props.reportData.total_income || 0
  
  // 准备收入数据
  for (const [category, stats] of Object.entries(categoryStats)) {
    if (stats.income && stats.income > 0) {
      incomeData.push({
        value: stats.income,
        name: category,
        percentage: totalIncome > 0 ? ((stats.income / totalIncome) * 100).toFixed(2) : 0
      })
    }
  }
  
  // 如果没有收入数据，显示提示
  if (incomeData.length === 0) {
    return {
      tooltip: {
        trigger: 'item'
      },
      series: [
        {
          name: '收入分类',
          type: 'pie',
          radius: ['40%', '70%'],
          data: [{
            value: 1,
            name: '暂无收入数据',
            itemStyle: { color: '#e4e7ed' }
          }],
          label: {
            show: true,
            formatter: '{b}',
            fontSize: 16
          }
        }
      ]
    }
  }
  
  return {
    tooltip: {
      trigger: 'item',
      formatter: '{b}: ¥{c} ({d}%)'
    },
    legend: {
      orient: 'vertical',
      left: 10,
      top: 'center'
    },
    series: [
      {
        name: '收入分类',
        type: 'pie',
        radius: ['40%', '70%'],
        avoidLabelOverlap: false,
        itemStyle: {
          borderRadius: 10,
          borderColor: '#fff',
          borderWidth: 2
        },
        label: {
          show: true,
          position: 'outside',
          formatter: '{b}: {d}%'
        },
        emphasis: {
          label: {
            show: true,
            fontSize: 14,
            fontWeight: 'bold'
          }
        },
        labelLine: {
          show: true
        },
        data: incomeData
      }
    ]
  }
})

// 支出分类占比饼图配置
const expensePieOption = computed(() => {
  const categoryStats = props.reportData.category_stats || {}
  const expenseData = []
  const totalExpense = props.reportData.total_expense || 0
  
  // 准备支出数据
  for (const [category, stats] of Object.entries(categoryStats)) {
    if (stats.expense && stats.expense > 0) {
      expenseData.push({
        value: stats.expense,
        name: category,
        percentage: totalExpense > 0 ? ((stats.expense / totalExpense) * 100).toFixed(2) : 0
      })
    }
  }
  
  // 如果没有支出数据，显示提示
  if (expenseData.length === 0) {
    return {
      tooltip: {
        trigger: 'item'
      },
      series: [
        {
          name: '支出分类',
          type: 'pie',
          radius: ['40%', '70%'],
          data: [{
            value: 1,
            name: '暂无支出数据',
            itemStyle: { color: '#e4e7ed' }
          }],
          label: {
            show: true,
            formatter: '{b}',
            fontSize: 16
          }
        }
      ]
    }
  }
  
  return {
    tooltip: {
      trigger: 'item',
      formatter: '{b}: ¥{c} ({d}%)'
    },
    legend: {
      orient: 'vertical',
      left: 10,
      top: 'center'
    },
    series: [
      {
        name: '支出分类',
        type: 'pie',
        radius: ['40%', '70%'],
        avoidLabelOverlap: false,
        itemStyle: {
          borderRadius: 10,
          borderColor: '#fff',
          borderWidth: 2
        },
        label: {
          show: true,
          position: 'outside',
          formatter: '{b}: {d}%'
        },
        emphasis: {
          label: {
            show: true,
            fontSize: 14,
            fontWeight: 'bold'
          }
        },
        labelLine: {
          show: true
        },
        data: expenseData
      }
    ]
  }
})

// 分类收支对比图表配置
const comparisonChartOption = computed(() => {
  const categoryStats = props.reportData.category_stats || {}
  const categories = Object.keys(categoryStats)
  const incomeData = categories.map(category => categoryStats[category].income || 0)
  const expenseData = categories.map(category => categoryStats[category].expense || 0)
  
  // 如果没有数据，显示提示
  if (categories.length === 0) {
    return {
      tooltip: {
        trigger: 'axis'
      },
      grid: {
        left: '3%',
        right: '4%',
        bottom: '3%',
        containLabel: true
      },
      series: []
    }
  }
  
  const baseOption = {
    tooltip: {
      trigger: 'axis',
      axisPointer: {
        type: chartType.value === 'line' ? 'cross' : 'shadow'
      },
      formatter: (params) => {
        let result = params[0].name + '<br/>'
        params.forEach(param => {
          if (param.value > 0) {
            result += `${param.marker}${param.seriesName}: ¥${formatAmount(param.value)}<br/>`
          }
        })
        return result
      }
    },
    legend: {
      data: ['收入', '支出'],
      top: 0
    },
    grid: {
      left: '3%',
      right: '4%',
      bottom: '15%',
      containLabel: true
    },
    xAxis: {
      type: 'category',
      data: categories,
      axisLabel: {
        rotate: 45,
        interval: 0
      }
    },
    yAxis: {
      type: 'value',
      axisLabel: {
        formatter: '¥{value}'
      }
    },
    series: [
      {
        name: '收入',
        type: chartType.value,
        data: incomeData,
        itemStyle: {
          color: '#67c23a'
        },
        emphasis: {
          focus: 'series'
        },
        // 只显示有数据的项
        dataFilter: {
          type: 'filter',
          config: {
            '>': 0
          }
        }
      },
      {
        name: '支出',
        type: chartType.value,
        data: expenseData,
        itemStyle: {
          color: '#f56c6c'
        },
        emphasis: {
          focus: 'series'
        },
        // 只显示有数据的项
        dataFilter: {
          type: 'filter',
          config: {
            '>': 0
          }
        }
      }
    ]
  }
  
  return baseOption
})

// 更新对比图表类型
const updateComparisonChart = () => {
  // 图表会自动根据chartType的变化更新
}

// 监听报表数据变化
watch(() => props.reportData, (newData) => {
  console.log('报表数据更新:', newData)
}, { deep: true })
</script>

<style scoped>
.report-visualization {
  padding: 20px 0;
}

/* 概览卡片 */
.overview-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.overview-card {
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.overview-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.income-card {
  border-left: 4px solid #67c23a;
}

.expense-card {
  border-left: 4px solid #f56c6c;
}

.balance-card {
  border-left: 4px solid #409eff;
}

.count-card {
  border-left: 4px solid #909399;
}

.card-content {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
}

.card-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  color: white;
}

.income-card .card-icon {
  background: linear-gradient(135deg, #67c23a 0%, #5eb83c 100%);
}

.expense-card .card-icon {
  background: linear-gradient(135deg, #f56c6c 0%, #f35a5a 100%);
}

.balance-card .card-icon {
  background: linear-gradient(135deg, #409eff 0%, #3688e6 100%);
}

.count-card .card-icon {
  background: linear-gradient(135deg, #909399 0%, #7e8287 100%);
}

.card-info {
  flex: 1;
}

.card-label {
  font-size: 14px;
  color: #666;
  margin-bottom: 4px;
}

.card-value {
  font-size: 24px;
  font-weight: 600;
  margin-bottom: 4px;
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
  color: #909399;
}

.card-change {
  font-size: 12px;
  display: flex;
  align-items: center;
  gap: 4px;
}

.card-change .positive {
  color: #67c23a;
}

.card-change .negative {
  color: #f56c6c;
}

.change-label {
  color: #909399;
}

.card-period {
  font-size: 12px;
  color: #909399;
}

/* 分类图表容器 */
.category-charts-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.chart-card-full {
  grid-column: 1 / -1;
}

.chart-card {
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  padding: 20px;
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.chart-title {
  font-size: 18px;
  font-weight: 600;
  color: #333;
  margin: 0;
}

.chart-content {
  height: 400px;
}

/* 饼图图表内容高度调整 */
.chart-card:not(.chart-card-full) .chart-content {
  height: 350px;
}

/* 详情表格 */
.detail-card {
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  padding: 20px;
}

.card-header {
  margin-bottom: 20px;
}

.card-title {
  font-size: 18px;
  font-weight: 600;
  color: #333;
  margin: 0;
}

/* 响应式设计 */
@media (max-width: 1200px) {
  .category-charts-container {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 968px) {
  .category-charts-container {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .overview-cards {
    grid-template-columns: 1fr;
  }
  
  .chart-content {
    height: 300px;
  }
  
  .chart-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
}
</style>