<template>
  <div class="wrapper">

    <!-- HEADER -->
    <div class="header">
      <h1>Class Schedule</h1>
      <div class="header-info">
        <div class="info-row">
          <span>Name</span>
          <div class="line"></div>
        </div>
        <div class="info-row">
          <span>Class</span>
          <div class="line"></div>
        </div>
      </div>
    </div>

    <!-- DROPDOWN -->
    <div class="select-area">
      <label for="day-select">Choose a day:</label>
      <select id="day-select" v-model="selectedDay">
        <option v-for="day in days" :key="day" :value="day">{{ day }}</option>
      </select>
    </div>

    <!-- TABLE -->
    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>TIME</th>
            <th>SUBJECT</th>
            <th>TEACHER</th>
            <th>ROOM</th>
            <th>NOTE</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="activity in currentDay.activities"
            :key="activity.id"
            :class="{ 'break-row': activity.type === 'break' }"
          >
            <td class="time-cell">{{ activity.time }}</td>
            <td
              class="subject-cell"
              :style="getSubjectStyle(activity)"
            >
              {{ activity.subject }}
            </td>
            <td class="normal-cell">{{ activity.teacher }}</td>
            <td class="normal-cell">{{ activity.room }}</td>
            <td class="note-cell"></td>
          </tr>
        </tbody>
      </table>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { timetableData, typeColors } from './data/timetable.js'

const days = Object.keys(timetableData)
const selectedDay = ref('Monday')

const currentDay = computed(() => timetableData[selectedDay.value])

function getSubjectStyle(activity) {
  if (activity.type === 'break') return {}
  const color = typeColors[activity.type] || '#3b82f6'
  return {
    color: color,
    fontWeight: 'bold'
  }
}
</script>

<style scoped>
.wrapper {
  max-width: 800px;
  margin: 0 auto;
  padding: 32px 20px;
  font-family: Arial, sans-serif;
}

/* HEADER */
.header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 24px;
}

.header h1 {
  font-family: Georgia, serif;
  font-size: 2.2rem;
  font-weight: normal;
  font-style: italic;
  color: #333;
}

.header-info {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding-top: 6px;
}

.info-row {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.85rem;
  color: #555;
}

.line {
  width: 140px;
  height: 1px;
  background: #999;
}

/* DROPDOWN */
.select-area {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.select-area label {
  font-size: 0.9rem;
  color: #374151;
}

.select-area select {
  padding: 7px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 0.9rem;
  background: white;
  cursor: pointer;
}

/* TABLE */
.table-wrap {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th {
  text-align: center;
  padding: 10px 8px;
  font-size: 0.8rem;
  color: #555;
  font-weight: bold;
  border: 1px solid #d1d5db;
  letter-spacing: 0.5px;
  background: #ffffff;
}

td {
  border: 1px solid #d1d5db;
  padding: 12px 10px;
  text-align: center;
  height: 48px;
}

.time-cell {
  font-size: 0.85rem;
  color: #555;
  font-weight: bold;
  white-space: nowrap;
  width: 80px;
}

.subject-cell {
  font-size: 0.85rem;
}

.normal-cell {
  font-size: 0.82rem;
  color: #6b7280;
}

.note-cell {
  width: 100px;
}

/* BREAK ROWS */
.break-row td {
  background: #f9fafb;
  color: #9ca3af;
  font-size: 0.78rem;
}
</style>