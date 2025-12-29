<template>
  <div class="app-container">
    <header class="header">
      <h1>中国地图可视化</h1>
      <p>基于 ECharts 的中国地图展示</p>
    </header>
    <main class="main-content">
      <div ref="mapContainer" class="map-container"></div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as echarts from 'echarts'

const mapContainer = ref(null)
let chartInstance = null

onMounted(async () => {
  if (mapContainer.value) {
    // 初始化图表
    chartInstance = echarts.init(mapContainer.value)
    
    // 从CDN加载中国地图数据
    try {
      const response = await fetch('https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json')
      const chinaGeoJson = await response.json()
      echarts.registerMap('china', chinaGeoJson)
      initMap()
    } catch (error) {
      console.error('加载地图数据失败:', error)
      // 如果CDN加载失败，显示提示信息
      chartInstance.setOption({
        title: {
          text: '地图数据加载失败，请检查网络连接',
          left: 'center',
          top: 'center',
          textStyle: {
            color: '#999',
            fontSize: 16
          }
        }
      })
    }
  }
})

const initMap = () => {
  if (!chartInstance) return
  
  // 配置选项
  const option = {
    title: {
      text: '中国地图',
      left: 'center',
      textStyle: {
        color: '#333',
        fontSize: 24
      }
    },
    tooltip: {
      trigger: 'item',
      formatter: '{b}<br/>数值: {c}'
    },
    visualMap: {
      min: 0,
      max: 1000,
      left: 'left',
      top: 'bottom',
      text: ['高', '低'],
      calculable: true,
      inRange: {
        color: ['#e0f3ff', '#0066cc']
      }
    },
    series: [
      {
        name: '中国',
        type: 'map',
        map: 'china',
        roam: true,
        emphasis: {
          label: {
            show: true,
            color: '#fff'
          },
          itemStyle: {
            areaColor: '#ff6b6b'
          }
        },
        itemStyle: {
          borderColor: '#fff',
          borderWidth: 1
        },
        data: generateRandomData()
      }
    ]
  }
  
  chartInstance.setOption(option)
  
  // 响应式调整
  window.addEventListener('resize', handleResize)
}

onUnmounted(() => {
  if (chartInstance) {
    chartInstance.dispose()
  }
  window.removeEventListener('resize', handleResize)
})

const handleResize = () => {
  if (chartInstance) {
    chartInstance.resize()
  }
}

// 生成随机数据用于演示
function generateRandomData() {
  const provinces = [
    '北京', '天津', '河北', '山西', '内蒙古', '辽宁', '吉林', '黑龙江',
    '上海', '江苏', '浙江', '安徽', '福建', '江西', '山东', '河南',
    '湖北', '湖南', '广东', '广西', '海南', '重庆', '四川', '贵州',
    '云南', '西藏', '陕西', '甘肃', '青海', '宁夏', '新疆', '台湾', '香港', '澳门'
  ]
  
  return provinces.map(name => ({
    name,
    value: Math.floor(Math.random() * 1000)
  }))
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.header {
  text-align: center;
  padding: 2rem;
  color: white;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
}

.header h1 {
  margin: 0 0 0.5rem 0;
  font-size: 2.5rem;
  font-weight: 700;
}

.header p {
  margin: 0;
  font-size: 1.1rem;
  opacity: 0.9;
}

.main-content {
  flex: 1;
  padding: 2rem;
  display: flex;
  justify-content: center;
  align-items: center;
}

.map-container {
  width: 100%;
  max-width: 1400px;
  height: 700px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  padding: 1rem;
}
</style>

