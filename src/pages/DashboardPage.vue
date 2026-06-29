<template>
  <div class="dashboard-page">
    <header class="page-header">
      <div>
        <h1>Главная панель</h1>
        <p>Общая сводка по фермам, участкам, линиям и партиям мидий</p>
      </div>
    </header>

    <section class="stats-grid">
      <div class="stat-card" v-for="item in stats" :key="item.title">
        <p>{{ item.title }}</p>
        <h2>{{ item.value }}</h2>
      </div>
    </section>

    <section class="content-card">
      <div class="card-header">
        <h2>Последние предупреждения и рекомендации</h2>
      </div>

      <p v-if="isLoading" class="state-text">Загрузка...</p>

      <table>
        <thead>
          <tr>
            <th>Дата</th>
            <th>Ферма</th>
            <th>Приоритет</th>
            <th>Текст</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="warning in warnings" :key="warning.id">
            <td>{{ warning.date }}</td>
            <td>{{ warning.farm }}</td>
            <td>
              <span class="priority" :class="warning.type">
                {{ warning.priority }}
              </span>
            </td>
            <td>{{ warning.text }}</td>
          </tr>
        </tbody>
      </table>
    </section>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { apiGet } from '../api'

const farms = ref([])
const locations = ref([])
const lines = ref([])
const batches = ref([])
const observations = ref([])
const events = ref([])
const isLoading = ref(false)

const averageMortality = computed(() => {
  const values = observations.value
    .map((item) => Number(item.mortality_percent))
    .filter((value) => !Number.isNaN(value))

  if (!values.length) {
    return '0%'
  }

  const sum = values.reduce((total, value) => total + value, 0)
  return `${(sum / values.length).toFixed(1)}%`
})

const warnings = computed(() => {
  const list = []

  observations.value.forEach((obs) => {
    const mortality = Number(obs.mortality_percent) || 0
    const fouling = Number(obs.fouling_percent) || 0

    const targetLine = lines.value.find(l => l.id === obs.line_id)
    const targetLoc = targetLine ? locations.value.find(loc => loc.id === targetLine.location_id) : null
    const targetFarm = targetLoc ? farms.value.find(f => f.id === targetLoc.farm_id) : null
    const farmName = targetFarm ? targetFarm.name : 'Плантация'

    if (mortality > 2.0) {
      list.push({
        id: `obs-mort-${obs.id}`,
        date: new Date(obs.observed_at).toLocaleDateString('ru-RU'),
        farm: farmName,
        priority: 'Критично',
        type: 'high', 
        text: `Обнаружена повышенная смертность мидий (${mortality}%). Срочно проверить патогены.`
      })
    }

    if (fouling > 30.0) {
      list.push({
        id: `obs-foul-${obs.id}`,
        date: new Date(obs.observed_at).toLocaleDateString('ru-RU'),
        farm: farmName,
        priority: 'Внимание',
        type: 'medium', 
        text: `Зафиксировано сильное обрастание хребтины на Линии №${obs.line_id} (${fouling}%). Рекомендуется очистка.`
      })
    }
    
    if (obs.mussel_condition === 'плохо' || obs.mussel_condition === 'критично') {
      list.push({
        id: `obs-cond-${obs.id}`,
        date: new Date(obs.observed_at).toLocaleDateString('ru-RU'),
        farm: farmName,
        priority: 'Критично',
        type: 'high',
        text: `Биолог сообщает о неудовлетворительном состоянии ракушки: "${obs.mussel_condition}".`
      })
    }
  })

  events.value.forEach((ev) => {
    const targetLine = lines.value.find(l => l.id === ev.line_id)
    const targetLoc = targetLine ? locations.value.find(loc => loc.id === targetLine.location_id) : null
    const targetFarm = targetLoc ? farms.value.find(f => f.id === targetLoc.farm_id) : null
    const farmName = targetFarm ? targetFarm.name : 'Плантация'

    if (ev.event_type === 'repair') {
      list.push({
        id: `ev-rep-${ev.id}`,
        date: new Date(ev.event_time).toLocaleDateString('ru-RU'),
        farm: farmName,
        priority: 'Обслуживание',
        type: 'low',
        text: `На Линии №${ev.line_id} ведутся ремонтные работы: ${ev.description}`
      })
    }
  })

  return list.sort((a, b) => b.id.localeCompare(a.id))
})

const stats = computed(() => [
  { title: 'Количество ферм', value: farms.value.length },
  { title: 'Количество участков', value: locations.value.length },
  { title: 'Количество линий', value: lines.value.length },
  { title: 'Количество партий', value: batches.value.length },
  { title: 'Средняя смертность', value: averageMortality.value },
  { title: 'Последние предупреждения', value: warnings.value.filter(w => w.type === 'high').length },
  { title: 'Последние рекомендации', value: warnings.value.filter(w => w.type === 'medium' || w.type === 'low').length }
])

const loadDashboard = async () => {
  try {
    isLoading.value = true
    const [loadedFarms, loadedLocations, loadedLines, loadedBatches, loadedObservations, loadedEvents] =
      await Promise.all([
        apiGet('/farms'),
        apiGet('/locations'),
        apiGet('/lines'),
        apiGet('/batches'),
        apiGet('/observations'),
        apiGet('/events')
      ])

    farms.value = loadedFarms
    locations.value = loadedLocations
    lines.value = loadedLines
    batches.value = loadedBatches
    observations.value = loadedObservations
    events.value = loadedEvents
  } catch {
    farms.value = []
    locations.value = []
    lines.value = []
    batches.value = []
    observations.value = []
    events.value = []
  } finally {
    isLoading.value = false
  }
}

onMounted(loadDashboard)
</script>


<style scoped>
.dashboard-page {
  min-height: 100vh;
  background: #f4f8fb;
  padding: 36px;
  color: #17324d;
}

.page-header {
  background: #ffffff;
  border-radius: 22px;
  padding: 28px 32px;
  margin-bottom: 24px;
  box-shadow: 0 12px 30px rgba(20, 44, 66, 0.07);
}

.page-header h1 {
  margin: 0 0 8px;
  font-size: 32px;
}

.page-header p {
  margin: 0;
  color: #6b7c8f;
  font-size: 16px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
  margin-bottom: 24px;
}

.stat-card {
  background: #ffffff;
  border-radius: 20px;
  padding: 22px;
  box-shadow: 0 12px 30px rgba(20, 44, 66, 0.07);
}

.stat-card p {
  margin: 0 0 10px;
  color: #6b7c8f;
  font-size: 14px;
}

.stat-card h2 {
  margin: 0;
  font-size: 30px;
  color: #17324d;
}

.content-card {
  background: #ffffff;
  border-radius: 22px;
  padding: 26px;
  box-shadow: 0 12px 30px rgba(20, 44, 66, 0.07);
  overflow-x: auto;
}

.card-header h2 {
  margin: 0 0 20px;
  font-size: 22px;
}

.state-text {
  margin: 0 0 16px;
  color: #6b7c8f;
  font-size: 14px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th {
  text-align: left;
  color: #6b7c8f;
  font-size: 14px;
  padding: 14px;
  border-bottom: 1px solid #e1eaf0;
}

td {
  padding: 14px;
  border-bottom: 1px solid #edf2f6;
  font-size: 15px;
}

.priority {
  display: inline-block;
  padding: 6px 10px;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 600;
}

.priority.high {
  background: #ffe8e6;
  color: #d93025;
}

.priority.medium {
  background: #fff4d8;
  color: #b7791f;
}

.priority.low {
  background: #e8f5fc;
  color: #2d9cdb;
}

@media (max-width: 1000px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 650px) {
  .dashboard-page {
    padding: 18px;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }
}
</style>
