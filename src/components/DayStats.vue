<template>
  <div class="stats">
    <div class="stat-box" v-for="stat in stats" :key="stat.label">
      <span class="stat-num">{{ stat.value }}</span>
      <span class="stat-text">{{ stat.label }}</span>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  activities: Array
})

const stats = computed(() => {
  const lessons = props.activities.filter(a => a.type !== 'break')
  const totalMins = lessons.reduce((sum, a) => sum + a.duration, 0)

  return [
    { label: 'Lessons',  value: lessons.length },
    { label: 'Hours',    value: (totalMins / 60).toFixed(1) },
    { label: 'Breaks',   value: props.activities.length - lessons.length },
  ]
})
</script>

<style scoped>
.stats {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
}

.stat-box {
  flex: 1;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 12px;
  text-align: center;
  background: #f9fafb;
}

.stat-num {
  display: block;
  font-size: 1.5rem;
  font-weight: bold;
  color: #3b82f6;
}

.stat-text {
  font-size: 0.75rem;
  color: #6b7280;
  text-transform: uppercase;
}
</style>