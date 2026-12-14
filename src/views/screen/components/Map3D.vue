<template>
  <div ref="map" class="map3d"></div>
</template>

<script>
import * as echarts from 'echarts'
import 'echarts-gl'
import chongqingGeo from '@/assets/geo/chongqing.json'
import baseImg from '@/assets/images/底座.png'
import labelBgImg from '@/assets/images/框(4).png'
import mapBgImg from '@/assets/images/map_bg.png'

/* 中心城区标签密集，抬高部分区县的悬浮高度避免互相遮挡（默认 4.5） */
const DISTRICT_ALTITUDES = {
  渝中区: 9,
  南岸区: 8.5,
  江北区: 7.5,
  九龙坡区: 6.5,
  沙坪坝区: 6,
  大渡口区: 5.5,
  渝北区: 5
}


export default {
  name: 'Map3D',
  props: {
    // 站点分布（文档 3.2）：[{ areaName, stationNbr, onlineNbr, abnormalNbr }]
    // areaName 为重庆区县名，与 geojson 的 properties.name 匹配，匹配不上时数值显示 0
    distribution: {
      type: Array,
      default: () => []
    }
  },
  data() {
    return {
      chart: null
    }
  },
  watch: {
    distribution() {
      if (this.chart) {
        this.chart.setOption({
          series: [{ id: 'districtValues', data: this.buildPins() }]
        })
      }
    }
  },
  mounted() {
    /* 图片预加载完成后再初始化：GL 生成符号贴图时若图片未解码会渲染成空白 */
    const urls = [baseImg, labelBgImg]
    Promise.all(urls.map(u => new Promise(resolve => {
      const img = new Image()
      img.onload = resolve
      img.onerror = resolve
      img.src = u
    }))).then(() => {
      this.$nextTick(() => {
        this.initMap()
        if (this.chart) this.chart.resize()
      })
    })
    window.addEventListener('resize', this.handleResize)
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.handleResize)
    if (this.chart) {
      this.chart.dispose()
      this.chart = null
    }
  },
  methods: {
    handleResize() {
      if (this.chart) this.chart.resize()
    },
    /* 标签图钉：定位到每个区县的中心点，value[2] 为悬浮高度，value[3] 为展示数值（站点数） */
    buildPins() {
      const valueMap = {}
      this.distribution.forEach(d => { valueMap[d.areaName] = d.stationNbr })
      return chongqingGeo.features.map(f => {
        const name = f.properties.name
        return {
          name,
          value: [...f.properties.center, DISTRICT_ALTITUDES[name] || 4.5, valueMap[name] || 0]
        }
      })
    },
    initMap() {
      echarts.registerMap('chongqing', chongqingGeo)

      const pins = this.buildPins()

      /* 底座标记：贴在地图表面（高度略高于 regionHeight 2.5），与悬浮标签分开 */
      const baseMarkers = chongqingGeo.features.map(f => ({
        name: f.properties.name,
        value: [...f.properties.center, 2.6, 0]
      }))

      this.chart = echarts.init(this.$refs.map)
      try {
        this.chart.setOption({
          backgroundColor: 'transparent',
          /* 顶层 geo3D 组件：渲染挤压立体地图，同时作为 scatter3D 的坐标系。
             注意：不能用 series.map3D 代替，否则 scatter3D 会报 geo "0" not found */
          geo3D: {
            map: 'chongqing',
            boxWidth: 110,
            boxHeight: 7,
            regionHeight: 2.5,
            shading: 'lambert',
            /* 表面贴图：geo3D 网格自带 texcoord0（按地图包围盒归一化），
               detailTexture 经 lambertMaterial 生效，颜色 = 区县色 × 纹理色 */
            lambertMaterial: {
              detailTexture: mapBgImg,
              textureTiling: 1,
              textureOffset: 0
            },
            itemStyle: {
              //color: 'transparent',
              borderColor: '#00e4ff',
              borderWidth: 2
            },
            label: { show: false },
            emphasis: {
              itemStyle: { color: '#00e4ff' },
              label: {
                show: true, formatter: p => `${p.name}`, color: '#ffffff', fontSize: 13
              }
            },
            light: {
              main: { intensity: 1.2, shadow: false, alpha: 50, beta: -20 },
              ambient: { intensity: 0.55 }
            },
            postEffect: {
              enable: true,
              bloom: { enable: true, bloomIntensity: 0.3 }
            },
            viewControl: {
              alpha: 45,
              beta: 0,
              distance: 120,
              minDistance: 60,
              maxDistance: 260,
              rotateSensitivity: 1,
              zoomSensitivity: 1,
              animation: false
            }
          },
          series: [
            {
              type: 'scatter3D',
              name: 'baseMarkers',
              id: 'baseMarkers',
              coordinateSystem: 'geo3D',
              symbol: 'none',
              symbolSize: 0,
              label: {
                show: true,
                position: 'top',
                distance: 0,
                formatter: () => ' ',
                color: 'transparent',
                padding: [5, 16],
                backgroundColor: { image: baseImg }
              },
              data: baseMarkers
            },
            {
              type: 'scatter3D',
              name: 'districtValues',
              id: 'districtValues',
              coordinateSystem: 'geo3D',
              symbol: 'none',
              symbolSize: 0,
              label: {
                show: true,
                position: 'top',
                distance: 18,
                formatter: p => `{num|${p.value[3]}}\n{name|${p.name}}`,
                color: '#fff',
                rich: {
                  num: {
                    fontSize: 14,
                    fontWeight: 600,
                    align: 'center',
                    lineHeight: 18,
                    color: '#fff'
                  },
                  name: {
                    fontSize: 12,
                    align: 'center',
                    lineHeight: 14,
                    color: '#fff'
                  }

                },
                align: 'center',
                verticalAlign: 'middle',
                minWidth: 160,
                padding: [3, 8],
                backgroundColor: { image: labelBgImg }
              },
              data: pins
            }
          ]
        })
      } catch (e) {
        console.error('[Map3D] setOption failed:', e)
      }
    }
  }
}
</script>

<style scoped>
.map3d {
  width: 100%;
  height: 100%;
}
</style>
