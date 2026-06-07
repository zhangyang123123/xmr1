<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const FOCUS_TIME = 25 * 60
const BREAK_TIME = 5 * 60

const TASKS_KEY = 'pomodoro_tasks'
const CURRENT_TASK_KEY = 'pomodoro_current_task'
const DAILY_DISTRIBUTION_PREFIX = 'pomodoro_distribution_'

const mode = ref('focus')
const timeLeft = ref(FOCUS_TIME)
const isRunning = ref(false)
const completedToday = ref(0)

const tasks = ref([])
const currentTaskId = ref(null)
const newTaskInput = ref('')

let timer = null
let audioContext = null

const totalTime = computed(() => mode.value === 'focus' ? FOCUS_TIME : BREAK_TIME)

const progress = computed(() => {
  return ((totalTime.value - timeLeft.value) / totalTime.value) * 100
})

const displayTime = computed(() => {
  const minutes = Math.floor(timeLeft.value / 60)
  const seconds = timeLeft.value % 60
  return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
})

const modeLabel = computed(() => mode.value === 'focus' ? '专注时间' : '休息时间')

const circumference = 2 * Math.PI * 140
const strokeDashoffset = computed(() => {
  return circumference - (progress.value / 100) * circumference
})

const todayKey = computed(() => {
  const d = new Date()
  return `pomodoro_${d.getFullYear()}_${d.getMonth() + 1}_${d.getDate()}`
})

const todayDistributionKey = computed(() => {
  const d = new Date()
  return `${DAILY_DISTRIBUTION_PREFIX}${d.getFullYear()}_${d.getMonth() + 1}_${d.getDate()}`
})

const currentTask = computed(() => {
  if (!currentTaskId.value) return null
  return tasks.value.find(t => t.id === currentTaskId.value) || null
})

const currentTaskName = computed(() => {
  return currentTask.value ? currentTask.value.name : '未选择任务'
})

const todayDistribution = computed(() => {
  const saved = localStorage.getItem(todayDistributionKey.value)
  if (!saved) return {}
  try {
    return JSON.parse(saved)
  } catch {
    return {}
  }
})

const todayDistributionList = computed(() => {
  const dist = todayDistribution.value
  return tasks.value
    .map(task => ({
      id: task.id,
      name: task.name,
      count: dist[task.id] || 0
    }))
    .filter(item => item.count > 0)
    .sort((a, b) => b.count - a.count)
})

function loadCompletedCount() {
  const saved = localStorage.getItem(todayKey.value)
  completedToday.value = saved ? parseInt(saved, 10) : 0
}

function saveCompletedCount() {
  localStorage.setItem(todayKey.value, String(completedToday.value))
}

function loadTasks() {
  const saved = localStorage.getItem(TASKS_KEY)
  if (saved) {
    try {
      tasks.value = JSON.parse(saved)
    } catch {
      tasks.value = []
    }
  }
  const savedCurrent = localStorage.getItem(CURRENT_TASK_KEY)
  if (savedCurrent) {
    currentTaskId.value = savedCurrent
  }
}

function saveTasks() {
  localStorage.setItem(TASKS_KEY, JSON.stringify(tasks.value))
}

function saveCurrentTask() {
  if (currentTaskId.value) {
    localStorage.setItem(CURRENT_TASK_KEY, currentTaskId.value)
  } else {
    localStorage.removeItem(CURRENT_TASK_KEY)
  }
}

function addTask() {
  const name = newTaskInput.value.trim()
  if (!name) return
  const task = {
    id: Date.now().toString(),
    name: name,
    pomodoros: 0,
    createdAt: Date.now()
  }
  tasks.value.push(task)
  saveTasks()
  newTaskInput.value = ''
}

function deleteTask(id) {
  const idx = tasks.value.findIndex(t => t.id === id)
  if (idx === -1) return
  tasks.value.splice(idx, 1)
  if (currentTaskId.value === id) {
    currentTaskId.value = null
    saveCurrentTask()
  }
  saveTasks()
}

function selectTask(id) {
  currentTaskId.value = currentTaskId.value === id ? null : id
  saveCurrentTask()
}

function incrementTaskPomodoro(taskId) {
  const task = tasks.value.find(t => t.id === taskId)
  if (!task) return
  task.pomodoros = (task.pomodoros || 0) + 1
  saveTasks()
}

function incrementTodayDistribution(taskId) {
  const dist = { ...todayDistribution.value }
  dist[taskId] = (dist[taskId] || 0) + 1
  localStorage.setItem(todayDistributionKey.value, JSON.stringify(dist))
}

function tick() {
  if (timeLeft.value > 0) {
    timeLeft.value--
  } else {
    handleTimerComplete()
  }
}

function startTimer() {
  if (isRunning.value) return
  if (typeof Notification !== 'undefined' && Notification.permission === 'default') {
    Notification.requestPermission()
  }
  isRunning.value = true
  timer = setInterval(tick, 1000)
}

function pauseTimer() {
  isRunning.value = false
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

function resetTimer() {
  pauseTimer()
  timeLeft.value = totalTime.value
}

function switchMode() {
  pauseTimer()
  mode.value = mode.value === 'focus' ? 'break' : 'focus'
  timeLeft.value = totalTime.value
}

function playSound() {
  try {
    if (!audioContext) {
      audioContext = new (window.AudioContext || window.webkitAudioContext)()
    }
    const oscillator = audioContext.createOscillator()
    const gainNode = audioContext.createGain()
    oscillator.connect(gainNode)
    gainNode.connect(audioContext.destination)
    oscillator.type = 'sine'
    oscillator.frequency.setValueAtTime(880, audioContext.currentTime)
    oscillator.frequency.setValueAtTime(660, audioContext.currentTime + 0.2)
    oscillator.frequency.setValueAtTime(880, audioContext.currentTime + 0.4)
    gainNode.gain.setValueAtTime(0.3, audioContext.currentTime)
    gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.8)
    oscillator.start(audioContext.currentTime)
    oscillator.stop(audioContext.currentTime + 0.8)
  } catch (e) {
    console.warn('Audio playback failed:', e)
  }
}

function sendNotification() {
  if (typeof Notification !== 'undefined' && Notification.permission === 'granted') {
    const title = mode.value === 'focus' ? '专注完成！' : '休息结束！'
    const body = mode.value === 'focus' ? '休息一下吧 ☕' : '开始下一个番茄钟吧 🚀'
    new Notification(title, { body })
  }
}

function handleTimerComplete() {
  pauseTimer()
  playSound()
  sendNotification()
  if (mode.value === 'focus') {
    completedToday.value++
    saveCompletedCount()
    if (currentTaskId.value) {
      incrementTaskPomodoro(currentTaskId.value)
      incrementTodayDistribution(currentTaskId.value)
    }
    mode.value = 'break'
  } else {
    mode.value = 'focus'
  }
  timeLeft.value = totalTime.value
}

function handleInputKeydown(e) {
  if (e.key === 'Enter') {
    addTask()
  }
}

watch(todayKey, () => {
  loadCompletedCount()
})

onMounted(() => {
  loadCompletedCount()
  loadTasks()
  if (typeof Notification !== 'undefined' && Notification.permission === 'default') {
    Notification.requestPermission()
  }
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="app" :class="mode">
    <div class="container">
      <h1 class="title">番茄钟</h1>

      <div class="task-section glass-panel">
        <div class="task-header">
          <span class="task-title">任务</span>
          <span class="current-task-name" :class="{ 'has-task': currentTask }">
            {{ currentTaskName }}
          </span>
        </div>

        <div class="task-input-row">
          <input
            v-model="newTaskInput"
            class="task-input"
            type="text"
            placeholder="添加任务，回车确认"
            @keydown="handleInputKeydown"
          />
          <button class="btn-add" @click="addTask">添加</button>
        </div>

        <div v-if="tasks.length" class="task-list">
          <div
            v-for="task in tasks"
            :key="task.id"
            class="task-item"
            :class="{ active: task.id === currentTaskId }"
            @click="selectTask(task.id)"
          >
            <span class="task-name">{{ task.name }}</span>
            <div class="task-right">
              <span class="task-pomodoros">🍅 {{ task.pomodoros || 0 }}</span>
              <button
                class="task-delete"
                @click.stop="deleteTask(task.id)"
                title="删除任务"
              >
                ×
              </button>
            </div>
          </div>
        </div>
        <div v-else class="task-empty">暂无任务，添加一个开始吧</div>
      </div>

      <div class="mode-tabs">
        <button
          class="mode-btn"
          :class="{ active: mode === 'focus' }"
          @click="mode === 'break' && switchMode()"
        >
          专注
        </button>
        <button
          class="mode-btn"
          :class="{ active: mode === 'break' }"
          @click="mode === 'focus' && switchMode()"
        >
          休息
        </button>
      </div>

      <div class="timer-wrapper">
        <svg class="progress-ring" viewBox="0 0 320 320">
          <circle
            class="progress-ring-bg"
            cx="160"
            cy="160"
            r="140"
          />
          <circle
            class="progress-ring-bar"
            cx="160"
            cy="160"
            r="140"
            :stroke-dasharray="circumference"
            :stroke-dashoffset="strokeDashoffset"
          />
        </svg>
        <div class="timer-center">
          <div class="time-display">{{ displayTime }}</div>
          <div class="mode-label">{{ modeLabel }}</div>
        </div>
      </div>

      <div class="controls">
        <button v-if="!isRunning" class="btn btn-primary" @click="startTimer">
          开始
        </button>
        <button v-else class="btn btn-warning" @click="pauseTimer">
          暂停
        </button>
        <button class="btn btn-secondary" @click="resetTimer">
          重置
        </button>
      </div>

      <div class="stats">
        <div class="stat-item">
          <span class="stat-count">{{ completedToday }}</span>
          <span class="stat-label">今日完成</span>
        </div>
        <div v-if="todayDistributionList.length" class="stat-item distribution-item">
          <span class="stat-label distribution-title">今日分布</span>
          <div class="distribution-list">
            <div
              v-for="item in todayDistributionList"
              :key="item.id"
              class="distribution-row"
            >
              <span class="dist-name">{{ item.name }}</span>
              <span class="dist-count">🍅 {{ item.count }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  transition: background-color 0.5s ease;
  overflow-y: auto;
  padding: 40px 20px;
}

.app.focus {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
}

.app.break {
  background: linear-gradient(135deg, #1a2e1a 0%, #1e3a1e 50%, #2d4a2d 100%);
}

.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  max-width: 480px;
}

.title {
  font-size: 2rem;
  font-weight: 300;
  color: #e8e8e8;
  margin: 0 0 24px 0;
  letter-spacing: 4px;
}

.glass-panel {
  background: rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  padding: 18px;
  width: 100%;
  margin-bottom: 28px;
}

.task-section {
  box-sizing: border-box;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
}

.task-title {
  font-size: 0.95rem;
  color: #aaa;
  letter-spacing: 2px;
  font-weight: 500;
}

.current-task-name {
  font-size: 0.9rem;
  color: #888;
  max-width: 60%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  transition: color 0.3s ease;
}

.current-task-name.has-task {
  color: #e94560;
  font-weight: 500;
}

.app.break .current-task-name.has-task {
  color: #52c58f;
}

.task-input-row {
  display: flex;
  gap: 8px;
  margin-bottom: 14px;
}

.task-input {
  flex: 1;
  padding: 10px 14px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  color: #fff;
  font-size: 0.9rem;
  font-family: inherit;
  transition: all 0.2s ease;
  outline: none;
}

.task-input::placeholder {
  color: #666;
}

.task-input:focus {
  border-color: rgba(233, 69, 96, 0.5);
  background: rgba(255, 255, 255, 0.08);
}

.app.break .task-input:focus {
  border-color: rgba(82, 197, 143, 0.5);
}

.btn-add {
  padding: 10px 18px;
  border: none;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.1);
  color: #ddd;
  font-size: 0.9rem;
  cursor: pointer;
  font-family: inherit;
  transition: all 0.2s ease;
}

.btn-add:hover {
  background: rgba(255, 255, 255, 0.18);
  color: #fff;
}

.task-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  max-height: 220px;
  overflow-y: auto;
}

.task-list::-webkit-scrollbar {
  width: 4px;
}

.task-list::-webkit-scrollbar-track {
  background: transparent;
}

.task-list::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 2px;
}

.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 14px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  cursor: pointer;
  border-left: 3px solid transparent;
  transition: all 0.2s ease;
}

.task-item:hover {
  background: rgba(255, 255, 255, 0.07);
}

.task-item.active {
  background: rgba(233, 69, 96, 0.1);
  border-left-color: #e94560;
}

.app.break .task-item.active {
  background: rgba(82, 197, 143, 0.1);
  border-left-color: #52c58f;
}

.task-name {
  flex: 1;
  color: #ddd;
  font-size: 0.9rem;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  margin-right: 10px;
}

.task-item.active .task-name {
  color: #fff;
  font-weight: 500;
}

.task-right {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}

.task-pomodoros {
  color: #f5a623;
  font-size: 0.85rem;
  font-weight: 500;
}

.task-delete {
  width: 22px;
  height: 22px;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.05);
  color: #888;
  font-size: 1rem;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
  padding: 0;
  font-family: inherit;
}

.task-delete:hover {
  background: rgba(233, 69, 96, 0.3);
  color: #fff;
}

.task-empty {
  text-align: center;
  color: #666;
  font-size: 0.85rem;
  padding: 8px 0;
}

.mode-tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 32px;
  background: rgba(255, 255, 255, 0.06);
  padding: 6px;
  border-radius: 12px;
}

.mode-btn {
  padding: 10px 28px;
  border: none;
  background: transparent;
  color: #888;
  font-size: 0.95rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: inherit;
}

.mode-btn.active {
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
}

.mode-btn:hover:not(.active) {
  color: #ccc;
}

.timer-wrapper {
  position: relative;
  width: 320px;
  height: 320px;
  margin-bottom: 40px;
}

.progress-ring {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}

.progress-ring-bg {
  fill: none;
  stroke: rgba(255, 255, 255, 0.06);
  stroke-width: 10;
}

.progress-ring-bar {
  fill: none;
  stroke-width: 10;
  stroke-linecap: round;
  transition: stroke-dashoffset 1s linear;
}

.app.focus .progress-ring-bar {
  stroke: #e94560;
}

.app.break .progress-ring-bar {
  stroke: #52c58f;
}

.timer-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
}

.time-display {
  font-size: 5rem;
  font-weight: 200;
  color: #fff;
  font-variant-numeric: tabular-nums;
  letter-spacing: 2px;
  line-height: 1;
  margin-bottom: 12px;
}

.mode-label {
  font-size: 0.95rem;
  color: #888;
  letter-spacing: 6px;
  text-transform: uppercase;
}

.controls {
  display: flex;
  gap: 16px;
  margin-bottom: 40px;
}

.btn {
  padding: 14px 36px;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.25s ease;
  font-family: inherit;
  min-width: 120px;
}

.btn-primary {
  background: #e94560;
  color: #fff;
}

.btn-primary:hover {
  background: #d13a54;
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(233, 69, 96, 0.3);
}

.app.break .btn-primary {
  background: #52c58f;
}

.app.break .btn-primary:hover {
  background: #46b07e;
  box-shadow: 0 8px 24px rgba(82, 197, 143, 0.3);
}

.btn-warning {
  background: #f5a623;
  color: #1a1a2e;
}

.btn-warning:hover {
  background: #e69512;
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(245, 166, 35, 0.3);
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.1);
  color: #ddd;
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.18);
  transform: translateY(-2px);
}

.stats {
  display: flex;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
  width: 100%;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 32px;
  background: rgba(255, 255, 255, 0.04);
  border-radius: 16px;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  min-width: 140px;
}

.distribution-item {
  align-items: flex-start;
}

.stat-count {
  font-size: 2.5rem;
  font-weight: 300;
  color: #fff;
  line-height: 1;
  margin-bottom: 8px;
}

.stat-label {
  font-size: 0.85rem;
  color: #888;
  letter-spacing: 2px;
}

.distribution-title {
  margin-bottom: 10px;
}

.distribution-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  width: 100%;
}

.distribution-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  gap: 16px;
}

.dist-name {
  font-size: 0.85rem;
  color: #ccc;
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.dist-count {
  font-size: 0.85rem;
  color: #f5a623;
  font-weight: 500;
  flex-shrink: 0;
}

@media (max-width: 480px) {
  .app {
    padding: 24px 16px;
  }
  .timer-wrapper {
    width: 280px;
    height: 280px;
  }
  .time-display {
    font-size: 4rem;
  }
  .btn {
    min-width: 100px;
    padding: 12px 24px;
  }
  .title {
    font-size: 1.5rem;
  }
  .stat-item {
    padding: 16px 20px;
    min-width: 120px;
  }
}
</style>
