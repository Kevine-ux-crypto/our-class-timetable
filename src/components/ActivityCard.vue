<template>
  <div class="card" :class="{ 'card-break': activity.type === 'break' }">

    <div class="card-left">
      <span class="time">{{ activity.time }}</span>
      <span class="duration">{{ activity.duration }}min</span>
    </div>

    <div class="card-right">
      <div class="card-top">
        <span class="subject">{{ activity.subject }}</span>
        <span
          v-if="activity.type !== 'break'"
          class="badge"
          :style="{ backgroundColor: typeColors[activity.type] }"
        >
          {{ activity.type }}
        </span>
      </div>

      <p class="desc">{{ activity.description }}</p>

      <div v-if="activity.teacher" class="meta">
        <span v-if="activity.teacher">👤 {{ activity.teacher }}</span>
        <span v-if="activity.room">📍 {{ activity.room }}</span>
      </div>
    </div>

  </div>
</template>

<script setup>
import { typeColors } from '../data/timetable.js'

defineProps({
  activity: Object
})
</script>

<style scoped>
.card {
  display: flex;
  gap: 16px;
  padding: 14px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  background: #ffffff;
  margin-bottom: 10px;
}

.card-break {
  background: #f9fafb;
  opacity: 0.7;
}

.card-left {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 60px;
}

.time {
  font-weight: bold;
  font-size: 0.95rem;
  color: #111827;
}

.duration {
  font-size: 0.72rem;
  color: #9ca3af;
  margin-top: 4px;
}

.card-right {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.card-top {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.subject {
  font-weight: bold;
  font-size: 0.95rem;
  color: #111827;
}

.badge {
  font-size: 0.65rem;
  color: #ffffff;
  padding: 2px 8px;
  border-radius: 99px;
  text-transform: capitalize;
}

.desc {
  font-size: 0.82rem;
  color: #6b7280;
}

.meta {
  display: flex;
  gap: 14px;
  font-size: 0.78rem;
  color: #9ca3af;
}
</style>